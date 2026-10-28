# OSP Release Repo Design

## Branches
### main
```mermaid
---
config:
  treeView:
    showIcons: true
---
treeView-beta
    .github/
        workflows/
            sync-upstream.yaml
            new-minor.yaml
            new-patch.yaml
            trigger-rebuild.yaml ## trigger rebuild for core/bundle/index application
    .konflux/
        config/ ## same has hack
        konflux-release-data ## same as hack
        openshift-pipelines ## same as hack
    .tekton/
    docs/
    hack/
        submodules/
            add.sh ## add new submodule and update upstream config.yaml dict in respective release
            remove.sh ## remove a submodule and update upstream config.yaml dict in respective release
            update.sh ## utility to locally sync or chery-pick or revert commits for a submodule
        release/
            get-upstream-comits.sh ## list of all upstream commits in a release
            new-minor.sh ## handles the creation of release branch
            new-patch.sh ## set new version and trigger all workflows required
            prune-version.sh ## remove an OSP version support by cleaning all references
            tag-release.sh ## add annotated tag that was used for release
            tag-upstream-jiras.sh ## tag all jiras with the fixVersion for a release
        ocp/
            add-ocp-support.sh ## generates RP and other resources when a new OCP version has to be added for a release
            prune-ocp.sh ## removes all OCP references when an OCP version support has to be removed
```

### release
```mermaid
---
config:
  treeView:
    showIcons: true
---
treeView-beta
    .konflux/
        dockerfiles/
            ...
        olm-catalog/ ## Same as downstream operator
            ...
        rpms-<repo>/
            rpms.in.yaml
            rpms.lock.yaml
            ubi.repo
        npm-<repo>/
            package-lock.json
            package.json
    .tekton/
        ...
    olm/ ## Same as downstream operator
        go.mod
        go.sum
        olm.go
        release-stage.txt
    upstream/
        ...
    project.yaml
```

#### Sub-directories

##### .konflux/dockerfiles

```mermaid
---
config:
  treeView:
    showIcons: true
    defaultIconPack: material-icon-theme
---
treeView-beta
    .konflux/
        dockerfiles/
            bundle/
                Dockerfile.bundle icon(logos:docker)
            index/
                Dockerfile.index-4.14
                Dockerfile.index-4.16
                Dockerfile.index-4.18
                Dockerfile.index-4.19
                Dockerfile.index-4.20
                Dockerfile.index-4.21
                Dockerfile.index-4.22
                Dockerfile.index-4.23
                Dockerfile.index-5.0
            osp-console-plugin/
                Dockerfile.console
            osp-console-plugin-pf5/
                Dockerfile.console
            osp-manual-approval-gate/
                Dockerfile.controller
                Dockerfile.webhook
            osp-multicluster-proxy-aae/
                Dockerfile.multicluster-proxy-aae
            osp-opc/
                Dockerfile.opc
            osp-syncer-service/
                Dockerfile.syncer-service
            osp-tekton-caches/
                Dockerfile.cache
            tektoncd-chains/
                Dockerfile.controller
            tektoncd-cli/
                Dockerfile.tkn
            tektoncd-hub/
                Dockerfile.api
                Dockerfile.db-migration
                Dockerfile.ui
            tektoncd-operator/
                Dockerfile.operator
                Dockerfile.proxy
                Dockerfile.webhook
            tektoncd-pipeline/
                Dockerfile.controller
                Dockerfile.entrypoint
                Dockerfile.events
                Dockerfile.nop
                Dockerfile.resolvers
                Dockerfile.sidecarlogresults
                Dockerfile.webhook
                Dockerfile.workingdirinit
            tektoncd-pipelines-as-code/
                Dockerfile.cli
                Dockerfile.controller
                Dockerfile.watcher
                Dockerfile.webhook
            tektoncd-pruner/
                Dockerfile.controller
                Dockerfile.webhook
            tektoncd-results/
                Dockerfile.api
                Dockerfile.retention-policy-agent
                Dockerfile.watcher
            tektoncd-kueue/
                Dockerfile.scheduler
            tektoncd-triggers/
                Dockerfile.controller
                Dockerfile.core-interceptors
                Dockerfile.eventlistenersink
                Dockerfile.webhook
            tektoncd-catalog-git-clone/
                Dockerfile.git-init
```

##### 
```mermaid
---
config:
  treeView:
    showIcons: true
---
treeView-beta
    upstream/
        osp-console-plugin ## submodule
        osp-console-plugin-pf5 ## submodule
        osp-manual-approval-gate ## submodule
        osp-multi-cluster-proxy-aae ## submodule
        osp-opc ## submodule
        osp-syncer-service ## submodule
        osp-tekton-caches ## submodule
        tektoncd-chains ## submodule
        tektoncd-cli ## submodule
        tektoncd-hub ## submodule
        tektoncd-operator ## submodule
        tektoncd-pipeline ## submodule
        tektoncd-pipelines-as-code ## submodule
        tektoncd-pruner ## submodule
        tektoncd-results ## submodule
        tektoncd-kueue ## submodule
        tektoncd-triggers ## submodule
        tektoncd-catalog-git-clone ## submodule
        config/
            branch.yaml ## upstream repo to branch mapping for the version
        patches/
            common.sed ## Can be used for sed go version
            <repo>/ ## Diffs to be applied to specific components, used in respective Dockerfiles
                diff.patch
```

## Workflows

### sync-upstream
```mermaid
flowchart TD
    start(select release branch - defaults to all<br>select repos to update - defaults to all) -->
    checkoutCurrent[checkout root with <br>submodules: false] -->
    updateSubmodule[init and update selected submodules] -->
    updateRPMs[update RPMs] -->
    commitAndPR[commit changes and<br>create one PR for each submodule listing all new commits in description] -->
    waitForCI{wait for PR CI to complete}
    waitForCI --> |green| mergePR[merge PR and wait for nudge]
    waitForCI --> |red| slackNotif[send a notification on Slack tagging RC]
```
