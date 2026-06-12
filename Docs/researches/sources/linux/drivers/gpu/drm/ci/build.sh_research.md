# Research: sources/linux/drivers/gpu/drm/ci/build.sh

## Purpose
This script builds DRM CI kernel images, selected device trees, modules, and install artifacts for arm32, arm64, and x86_64 jobs. It also optionally uploads kernel files and install payloads to MinIO/S3 for test stages.

## Important APIs/Data Structures
- `KERNEL_ARCH`, `GCC_ARCH`, `DEBIAN_ARCH`, `KERNEL_IMAGE_NAME`, and `DEVICE_TREES` describe architecture-specific outputs.
- `DEFCONFIG`, `MERGE_FRAGMENT`, `ENABLE_KCONFIGS`, and `DISABLE_KCONFIGS` define kernel configuration mutations.
- `UPLOAD_TO_MINIO`, `S3_JWT_FILE`, and `PIPELINE_ARTIFACTS_BASE` control artifact upload.
- The `install/` directory is the handoff payload copied from Mesa CI assets, `bin/ci`, and `drivers/gpu/drm/ci`.

## Control Flow
The script prepares the container, installs needed packages, selects architecture variables and DTBs, forces BFD linker symlinks into `PATH`, configures Git identity, clears stale rebase state, optionally merges external-fixes branches, builds the kernel config, applies Kconfig toggles, builds images, DTBs, and modules, packages install assets, optionally uploads images and `kernel-files.tar.zst`, then creates `artifacts/install.tar` plus a saved kernel config.

## Dependencies
It depends on the kernel build system, scripts under `scripts/`, container pre/post build hooks, Git, cross-compilers, BFD linkers, `ci-fairy`, xz, tar, zstd, and Mesa CI files downloaded by the outer GitLab configuration.

## Integration Points
`build.yml` runs this script for build-only and testing kernels. `test.yml` later extracts `artifacts/install.tar`; `lava-submit.sh` and `igt_runner.sh` are copied into that payload.

## Risks
External-fixes branch merging changes the source tree during CI and can make failures depend on remote branch state. Architecture DTB lists are hardcoded and can drift from hardware jobs. Linker override symlinks work around container constraints but could hide toolchain issues. Upload path or token failures break test stages even after a successful kernel build.

## Test/Build Signals
Successful signals include built image files under `/kernel`, copied DTBs for ARM targets, `make modules_install`, optional `vmlinux.xz` upload, `artifacts/install.tar`, and `${CI_JOB_NAME}_config` in artifacts.
