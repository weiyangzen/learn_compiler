# Research: sources/linux/drivers/gpu/drm/ci/build.yml

## Purpose
This GitLab CI fragment defines the DRM kernel and IGT build jobs for arm32, arm64, and x86_64, plus disables many inherited Mesa build jobs that are not used by this DRM CI subset.

## Important APIs/Data Structures
- `.build` is the base build-only job that archives `artifacts` and runs `drivers/gpu/drm/ci/build.sh`.
- `.build:arm32`, `.build:arm64`, and `.build:x86_64` set `DEFCONFIG`, `KERNEL_IMAGE_NAME`, and `KERNEL_ARCH`.
- `igt:*` jobs run `build-igt.sh`; `testing:*` jobs build uploadable test kernels; `build:*` jobs provide build-only coverage.
- `ENABLE_KCONFIGS`, `DISABLE_KCONFIGS`, `UPLOAD_TO_MINIO`, and `MERGE_FRAGMENT` are the main knobs passed to `build.sh`.

## Control Flow
Jobs inherit the base build job and architecture templates, then override variables or script lines for IGT builds and test kernels. Test builds enable lockdep/WW mutex debug options and upload artifacts. Later entries set `rules: when: never` for inherited Mesa jobs that should not run in this pipeline.

## Dependencies
It depends on anchors and templates from the top-level GitLab CI includes, especially `.build-rules` and Debian build templates. It invokes only scripts from the listed CI directory for kernel and IGT work.

## Integration Points
The generated artifacts feed `test.yml` LAVA and software-driver jobs. `gitlab-ci.yml` includes this file and defines stages/rules used here.

## Risks
Hardcoded architecture configs and disabled inherited jobs can drift from upstream templates. If a disabled inherited job becomes a dependency elsewhere, the pipeline can fail in non-obvious ways. Kconfig fragments must match the scripts and architecture assumptions in `build.sh`.

## Test/Build Signals
Signals are the presence of `igt:arm32`, `igt:arm64`, `igt:x86_64`, `testing:*`, and build-only jobs in the pipeline, with artifacts produced from `build.sh` or `build-igt.sh` and no unexpected inherited Mesa jobs scheduled.
