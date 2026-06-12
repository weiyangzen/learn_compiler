# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/fmv/baremetal.inc

## Purpose
Provides a bare-metal AArch64 FMV initialization path where OS feature discovery is unavailable.

## Important APIs/Data Structures
Defines a minimal feature initialization hook and SME state bit handling such as `SME_STATE_HAS_SME_BIT_X0` for environments that can provide state directly.

## Control Flow
The fragment avoids OS syscalls and uses compile-time or low-level state assumptions to initialize `__aarch64_cpu_features` conservatively.

## Dependencies
Includes `stdint.h`; otherwise it relies on surrounding definitions from `aarch64.c` and `aarch64.h`.

## Integration Points
Selected when `TARGET_BAREMETAL_AARCH64` is defined.

## Risks
Bare-metal deployments vary widely; a conservative implementation may miss optimizations, while optimistic bits can dispatch to unsupported instructions.

## Test/Build Signals
Cross-build for bare-metal AArch64 and validate that feature bits match the board/runtime contract used by the firmware.
