# Research: sources/linux/drivers/gpu/drm/ci/test.yml

## Purpose
This CI fragment defines DRM runtime testing jobs: common LAVA execution, software-driver execution, and per-driver/per-board IGT jobs for msm, rockchip, i915, amdgpu, mediatek, meson, panfrost, panthor, virtio_gpu, and vkms.

## Important APIs/Data Structures
- `.lava-test`, `.lava-igt:arm32`, `.lava-igt:arm64`, and `.lava-igt:x86_64` define hardware test execution through LAVA and `igt_runner.sh`.
- `.software-driver` runs IGT under crosvm for software drivers.
- Device templates set `DRIVER_NAME`, `GPU_VERSION`, `DEVICE_TYPE`, `DTB`, `BOOT_METHOD`, `KERNEL_IMAGE_TYPE`, `LAVA_FIRMWARE`, and `RUNNER_TAG`.
- `parallel` controls job-level IGT sharding for many boards.

## Control Flow
Hardware jobs inherit LAVA setup, extract `artifacts/install.tar`, and submit through `lava-submit.sh`. Software-driver jobs extract the same install payload, link it at `/install`, move the x86 kernel image, and run crosvm with `igt_runner.sh`. Device jobs specialize templates by board and driver, which in turn select the xfail files consumed by the runner.

## Dependencies
It depends on build artifacts from `testing:*`, IGT artifacts from `igt:*`, Debian test containers, LAVA templates and farm rules, crosvm runner scripts copied by `build.sh`, and xfail files in the CI directory.

## Integration Points
The file ties together build outputs, hardware lab scheduling, per-board variables, and `igt_runner.sh`. The xfail naming convention `${DRIVER_NAME}-${GPU_VERSION}` is shared with the xfail text files.

## Risks
Board variables are dense and easy to mismatch: an incorrect `GPU_VERSION` selects the wrong xfail baseline, while wrong `DTB` or `BOOT_METHOD` prevents boot. Parallel sharding changes coverage per job. Software-driver jobs depend on crosvm and kernel/module packaging from build artifacts.

## Test/Build Signals
Signals are scheduled jobs per stage/driver, successful artifact extraction, LAVA submissions or crosvm boots, IGT JUnit output, and expected-baseline behavior from matching xfail files.
