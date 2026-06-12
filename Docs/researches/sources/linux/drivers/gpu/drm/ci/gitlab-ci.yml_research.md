# Research: sources/linux/drivers/gpu/drm/ci/gitlab-ci.yml

## Purpose
This is the top-level DRM GitLab CI configuration. It pins external Mesa/DRM CI assets, defines shared variables, includes local CI fragments, declares stages, and defines global rules plus sanity/archive/doc jobs.

## Important APIs/Data Structures
- Top-level variables pin `DRM_CI_PROJECT_PATH`, `DRM_CI_COMMIT_SHA`, `IGT_VERSION`, ci-template commit, S3 paths, kernel artifact paths, and runner priority tags.
- `default.before_script` downloads Mesa CI helper files, sets up the environment, and stores an S3 JWT token file.
- `include` pulls freedesktop templates, pinned Mesa CI fragments, local DRM CI fragments, and lab status.
- Rule anchors such as `is-merge-attempt`, `is-post-merge`, `is-merge-request`, `is-push-to-fork`, `is-scheduled-pipeline`, and `is-direct-push` drive job scheduling.

## Control Flow
The pipeline downloads pinned helper assets before jobs, evaluates shared rule sets to avoid duplicate or inappropriate jobs, runs stages from sanity through container/build/static/kunit/code-validation and per-driver hardware stages, and delegates most job definitions to included local fragments. `make-git-archive` pushes daily archives, `sanity` validates CI rules/merge readiness, and docs-related inherited jobs are kept as references.

## Dependencies
It depends on GitLab CI, freedesktop ci-templates, pinned Mesa CI content, S3/MinIO credentials, curl, tar, ci-fairy, and local files included from `drivers/gpu/drm/ci`. It also references lab-status data from a remote URL.

## Integration Points
Every listed CI YAML and shell script hangs off this file through includes, variables, stages, and default setup. Build artifacts flow through the S3 variables defined here, and test jobs consume runner tags and LAVA defaults from this file.

## Risks
The configuration is tightly pinned to external commits; mismatches between local CI fragments and pinned Mesa CI templates can break jobs. Token handling must preserve `S3_JWT_FILE` and avoid leaking JWT environment variables. Complex rule anchors make it easy to accidentally skip or duplicate jobs for merge, fork, scheduled, and direct-push pipelines.

## Test/Build Signals
Signals include successful default setup download, valid includes, correctly ordered stages, scheduled/manual behavior matching rule anchors, sanity job output, and artifacts under the S3 paths defined by `PIPELINE_ARTIFACTS_BASE` and `JOB_ARTIFACTS_BASE`.
