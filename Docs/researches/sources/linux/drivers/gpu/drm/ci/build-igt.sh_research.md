# Research: sources/linux/drivers/gpu/drm/ci/build-igt.sh

## Purpose
This script builds a pinned `igt-gpu-tools` checkout for DRM CI and uploads the resulting `/igt` installation as `igt.tar.gz` to the pipeline artifact bucket.

## Important APIs/Data Structures
- `IGT_VERSION` selects the checkout to build.
- `generate_testlist()` expands IGT's `test-list.txt` into `ci-testlist.txt`, adding `test@subtest` entries when a binary reports subtests.
- `MESON_OPTIONS`, `EXTRA_MESON_ARGS`, `KERNEL_ARCH`, and `FDO_CI_CONCURRENT` control build configuration and parallelism.
- `S3_ARTIFACT_NAME`, `S3_JWT_FILE`, and `PIPELINE_ARTIFACTS_BASE` drive artifact upload.

## Control Flow
The script clones IGT without checkout, checks out the pinned version, optionally creates an armhf cross file, assembles Meson options, disables the Xe driver for ARM targets, builds and installs to `/igt`, sets architecture-specific library paths, generates the CI test list, archives `/igt`, compresses it, and uploads it with `ci-fairy s3cp`.

## Dependencies
It depends on Git, Meson, Ninja, IGT build dependencies from the container, optional Mesa CI cross-file helpers, `ci-fairy`, and S3 credentials. It assumes `/igt/libexec/igt-gpu-tools/test-list.txt` exists after install.

## Integration Points
The uploaded artifact is consumed by `igt_runner.sh` in hardware and software-driver jobs. `build.yml` invokes this script from the `igt:arm32`, `igt:arm64`, and `igt:x86_64` jobs.

## Risks
The script assumes the pinned IGT version is buildable with the current container. `generate_testlist()` tolerates failing `--list-subtests`, which can mask broken IGT binaries by treating them as tests without subtests. Artifact upload failure blocks downstream test jobs.

## Test/Build Signals
Signals are successful Meson configuration, successful Ninja install, a populated `ci-testlist.txt`, creation of `artifacts/igt.tar`, and successful S3 upload to `${PIPELINE_ARTIFACTS_BASE}/${KERNEL_ARCH}/igt.tar.gz`.
