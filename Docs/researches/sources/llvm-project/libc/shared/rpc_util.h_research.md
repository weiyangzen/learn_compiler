# Research: sources/llvm-project/libc/shared/rpc_util.h

## Purpose
Provides the freestanding utility layer used by shared RPC code on both CPU and GPU targets.

## Important APIs/Data Structures
Defines `RPC_ATTRS`, GPU target detection, minimal traits (`remove_cv`, `is_pointer`, `is_complete`, etc.), `span`, `conditional_t`, `move`, `forward`, integer sequences, `optional`, `array`, `tuple`, `get`, `apply`, lane intrinsics, `align_up`, `lane_value`, `advance`, `rpc_memcpy`, `string_length`, and `function_traits`.

## Control Flow
Template helpers are resolved at compile time. Runtime helpers branch on `RPC_TARGET_IS_GPU`: GPU builds call `gpuintrin.h` operations for lane sync, masks, ballots, and interrupts; host builds return single-lane defaults.

## Dependencies
Includes only `<stddef.h>` and `<stdint.h>` plus optional `gpuintrin.h`, making it suitable for constrained device builds.

## Integration Points
Used by `rpc.h` and `rpc_dispatch.h` as a self-contained substitute for standard library features unavailable or undesirable in shared/device code.

## Risks
These are minimal implementations with narrower semantics than the C++ standard library. GPU/host divergence in `lane_value` and lane masks is a source of subtle protocol bugs.

## Test/Build Signals
Build signals include successful host and GPU compilation without standard library dependencies. Runtime signals are transport tests that exercise lane masks, optional port returns, tuple packing, and memory copy helpers.
