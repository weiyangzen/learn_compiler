# Research: sources/gcc/libgo/go/sync/atomic/atomic.c

## Purpose
This file implements the public `sync/atomic` operations for libgo in C, exporting them under Go symbol names. It provides portable atomic primitives for user-facing Go code on top of GCC `__atomic` builtins.

## Important APIs/Data Structures
- Exported operations via `__asm__` symbol mapping:
  - Swaps: `SwapInt32`, `SwapInt64`, `SwapUint32`, `SwapUint64`, `SwapUintptr`
  - Compare-and-swap: `CompareAndSwapInt32`, `CompareAndSwapInt64`, `CompareAndSwapUint32`, `CompareAndSwapUint64`, `CompareAndSwapUintptr`
  - Adds: `AddInt32`, `AddUint32`, `AddInt64`, `AddUint64`, `AddUintptr`
  - Loads: `LoadInt32`, `LoadInt64`, `LoadUint32`, `LoadUint64`, `LoadUintptr`, `LoadPointer`
  - Stores: `StoreInt32`, `StoreInt64`, `StoreUint32`, `StoreUint64`, `StoreUintptr`
- Shared dependency on runtime entry `panicUnaligned` for invalid 64-bit alignment.

No structs are defined; functionality is a flat exported wrapper set.

## Control Flow
Each function is a thin adapter:
1. For 64-bit values, optionally check 8-byte alignment and call `panicUnaligned` if needed.
2. Execute the appropriate GCC builtin with sequential consistency ordering.
3. Return the builtin result if applicable.

Unlike the runtime-internal atomic layer, this public package file does not expose separate acquire/release variants; the interface is centered on the classic `sync/atomic` API.

## Dependencies
- `stdint.h`
- `runtime.h` for type aliases, `GOSYM_PREFIX`, and runtime symbol visibility
- GCC/compatible `__atomic_*` builtins and `no_split_stack`

## Integration Points
- Provides the low-level implementation backing Go package `sync/atomic`.
- Shares `panicUnaligned` with runtime internal atomic code, so alignment enforcement behavior is consistent across public and private atomic paths.
- `LoadPointer` is the pointer-specific bridge for Go pointer atomics.

## Risks
- Alignment requirements for 64-bit operations are strict and runtime-enforced.
- All operations use sequential consistency, which is safe but can be more conservative than some runtimes might prefer for performance-sensitive paths.
- The file assumes compiler support for the GCC atomic builtins and correct code generation across targets.

## Test/Build Signals
- Symbol names map to the public `sync/atomic` package, so this file is production-critical.
- The one-function-per-operation style and direct builtin usage indicate that most behavioral testing occurs through Go package tests rather than standalone C tests.
