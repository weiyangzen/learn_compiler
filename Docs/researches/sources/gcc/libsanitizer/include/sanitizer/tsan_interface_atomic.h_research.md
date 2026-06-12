# Research: sources/gcc/libsanitizer/include/sanitizer/tsan_interface_atomic.h

## Purpose
This header defines ThreadSanitizer’s public atomic-operation ABI. It lets instrumented code or supporting runtimes route atomic loads, stores, RMW operations, compare-exchange operations, and fences through TSan-aware entry points.

## Important APIs/data structures
- Atomic storage typedefs: `__tsan_atomic8/16/32/64` and optional `__tsan_atomic128`.
- `__tsan_memory_order` is the ABI-stable enum for relaxed through sequentially consistent ordering. The comment explicitly marks it as ABI and warns against changing it.
- Per-width function families exist for load, store, exchange, fetch-add/sub/and/or/xor/nand, weak and strong compare-exchange, and compare-exchange returning the old value.
- Fence entry points: `__tsan_atomic_thread_fence()` and `__tsan_atomic_signal_fence()`.

## Control flow
The header itself is declarative, but it encodes the full atomic call path expected by instrumentation. Callers choose width and memory order, invoke the matching function, and hand failure memory orders separately for compare-exchange operations. Preprocessor flow also selects whether 128-bit support is exposed.

## Dependencies
It depends on `sanitizer/common_interface_defs.h` and compiler feature detection for `__int128`. The comment links the ABI to libc++ atomic expectations, which signals tight integration with toolchain code generation.

## Integration points
This file integrates directly with compiler-inserted atomic lowering, sanitizer runtime implementations, and any library code that needs a stable C interface for TSan-aware atomics.

## Risks
Because the enum values are part of the ABI, accidental reordering would break runtime compatibility. Conditional 128-bit support is another compatibility edge: clients must respect `__TSAN_HAS_INT128` and avoid assuming uniform availability across toolchains.

## Test/build signals
The main signal is ABI discipline: fixed typedef names, a stable memory-order enum, and one symbol family per width/operation. The listed subset contains no direct tests for these calls, so interface regularity is the strongest available build signal.
