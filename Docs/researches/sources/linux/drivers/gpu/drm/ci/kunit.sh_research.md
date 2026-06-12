# Research: sources/linux/drivers/gpu/drm/ci/kunit.sh

## Purpose
This script runs DRM-related KUnit tests through the kernel `kunit.py` runner for the architecture selected by CI.

## Important APIs/Data Structures
- `KERNEL_ARCH` is mapped into `ARCH` for the kernel build system.
- The command uses `./tools/testing/kunit/kunit.py run --kunitconfig=drivers/gpu/drm --cross_compile=auto`.
- `PATH` is prefixed with `/usr/bin` to make the intended toolchain visible.

## Control Flow
The script enables strict shell behavior, exports `ARCH`, adjusts `PATH`, and invokes the KUnit runner with the DRM kunitconfig. KUnit handles build, boot, and test execution.

## Dependencies
It depends on Python KUnit tooling in the kernel tree, QEMU packages installed by `kunit.yml`, LLVM packages from the same job, and cross-compile auto-detection.

## Integration Points
`kunit.yml` runs this script for arm32, arm64, and x86_64 jobs in the `kunit` stage. It is independent of the hardware IGT path.

## Risks
Architecture naming must match KUnit expectations. `--cross_compile=auto` can choose different toolchains as containers change. Failures may come from build, QEMU boot, or test assertions, so logs need careful reading.

## Test/Build Signals
Signals are KUnit build output, QEMU run output, and pass/fail summaries from `kunit.py` for the `drivers/gpu/drm` kunitconfig.
