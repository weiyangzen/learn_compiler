# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interface_atomic.cpp

## Purpose
This file implements TSan's compiler/runtime ABI for atomic operations. It performs the real atomic operation while modeling memory-order semantics in TSan's vector-clock synchronization state and marking atomic memory accesses.

## Important APIs/Data Structures
The file defines operation structs `OpLoad`, `OpStore`, `OpExchange`, `OpFetchAdd`, `OpFetchSub`, `OpFetchAnd`, `OpFetchOr`, `OpFetchXor`, `OpFetchNand`, `OpCAS`, and `OpFence`. It exposes `__tsan_atomic{8,16,32,64,128}_*` C APIs and Go-specific `__tsan_go_atomic*` APIs under `SANITIZER_GO`. Optional 128-bit atomics use `mutex128` when native compare-and-swap is unavailable.

## Control Flow
Public atomic functions convert integer memory-order values with `to_morder`, run adaptive delay hooks, process pending signals, and either perform a raw operation when synchronization is ignored or call the operation's TSan-aware implementation. Relaxed paths mostly call `MemoryAccess` plus raw atomic operations. Acquire/release paths retrieve or create `SyncVar` metadata, lock it, update thread clocks via acquire/release/release-store operations, and increment epochs after releasing operations.

## Dependencies
Dependencies include sanitizer mutex and placement-new helpers, stacktrace, adaptive delay, flags, `tsan_interface.h`, and `tsan_rtl.h`. It relies on compiler builtins and sanitizer atomic wrappers for actual operations.

## Integration Points
The declarations are in `tsan_interface.h` and must match the public atomic ABI. Apple OSAtomic interceptors call these functions. Compiler instrumentation for C/C++ atomics and Go runtime instrumentation enter through this file.

## Risks
Atomic memory-order modeling is performance critical and correctness sensitive. Fence modeling is marked not implemented beyond a hardware barrier. 128-bit emulation assumes no uninstrumented concurrent access. `to_morder` masks extra compiler flags; mistakes here can mis-model synchronization.

## Test/Build Signals
Tests should cover all operation families, memory orders, compare-exchange success and failure ordering, forced seq_cst mode, ignored-sync mode, 128-bit availability and fallback, and Go atomic ABI paths. Performance regressions in relaxed atomics are important signals.
