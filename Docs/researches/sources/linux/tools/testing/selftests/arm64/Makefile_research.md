# Research: sources/linux/tools/testing/selftests/arm64/Makefile

## Purpose
This Makefile gates and orchestrates arm64-specific kselftest subtargets.

## Important APIs/Data Structures
It computes `ARCH`, conditionally sets `ARM64_SUBTARGETS` to `tags signal pauth fp mte bti abi gcs` on arm64/aarch64, defines common `CFLAGS`, `top_srcdir`, `OUTPUT`, and exports build variables to subdirectories.

## Control Flow
`all`, `install`, `run_tests`, `emit_tests`, and `clean` loop over `ARM64_SUBTARGETS`, create output directories, and invoke each subtarget Makefile. On non-arm64 architectures, the target list is empty, so these rules do no test work.

## Dependencies
It depends on kselftest headers, installed kernel headers through `KHDR_INCLUDES`, tools include headers, and each arm64 subtarget directory.

## Integration Points
The top-level selftests Makefile enters this directory as the `arm64` collection. Subdirectories inherit exported flags and source-root paths.

## Risks
Architecture detection suppresses tests unless `ARCH` is overridden for cross-building. Failures in subtargets propagate unless `FORCE_TARGETS` changes behavior.

## Test/Build Signals
On arm64, successful build emits outputs under per-subtarget directories. On non-arm64, `emit_tests` intentionally produces no output.
