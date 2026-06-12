# Research: sources/linux/drivers/gpu/drm/ci/image-tags.yml

## Purpose
This file centralizes the pinned container, kernel, package, firmware, and conditional build tags used by the DRM CI pipeline.

## Important APIs/Data Structures
- `CONTAINER_TAG` is the common base for Debian build/test tags.
- `KERNEL_TAG`, `KERNEL_REPO`, `PKG_REPO_REV`, `FIRMWARE_TAG`, and `FIRMWARE_REPO` pin runtime assets.
- Conditional tags define versions for ANGLE, crosvm, and piglit; `CROSVM_TAG` aliases the crosvm conditional tag.

## Control Flow
GitLab variable expansion feeds these tag values into included container and test templates. Jobs then pull or publish images and assets using these versions rather than calculating them locally.

## Dependencies
It depends on `gitlab-ci.yml` including it and on container templates expecting these variable names. The tag values must exist in the referenced registries or repositories.

## Integration Points
`container.yml`, external ci-templates, and test jobs use these variables to select container images, rootfs kernels, package repository revisions, firmware bundles, and crosvm builds.

## Risks
A single stale or nonexistent tag can break many jobs. Reusing one `CONTAINER_TAG` across several image roles simplifies updates but couples build and test container rollouts.

## Test/Build Signals
Signals are successful image pulls/builds using `20260108-mesa-igt`, successful rootfs/kernel asset resolution for `v6.16-mesa-9d85`, and crosvm jobs using the pinned crosvm tag.
