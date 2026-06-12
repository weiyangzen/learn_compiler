# Research: sources/gcc/libsanitizer/tsan/tsan_interface_atomic.cpp

## Purpose
This file implements ThreadSanitizer’s atomic-operation ABI for C/C++ and Go. It models atomic memory accesses, synchronization clocks, compare-exchange semantics, fences, and platform fallbacks such as emulated 128-bit atomics.

## Important APIs/Data Structures
- Memory-order helpers: `IsReleaseOrder`, `IsAcquireOrder`, `IsAcqRelOrder`, `to_mo`, `to_morder`, and `convert_morder`.
- Primitive atomic backends: `func_xchg`, `func_add`, `func_sub`, `func_and`, `func_or`, `func_xor`, `func_nand`, `func_cas`.
- Operation structs: `OpLoad`, `OpStore`, `OpExchange`, `OpFetchAdd/Sub/And/Or/Xor/Nand`, `OpCAS`, and `OpFence`.
- Shared execution helper: `AtomicImpl`.
- Runtime synchronization state uses `SyncVar`, `SlotLocker`, thread clocks, and `MemoryAccess(... kAccessAtomic)`.
- Optional `mutex128` serializes software-emulated 128-bit operations when hardware support is unavailable.

## Control Flow
- Public exported functions such as `__tsan_atomic32_load` or `__tsan_atomic64_fetch_add` normalize the memory-order integer and dispatch through `AtomicImpl`.
- `AtomicImpl` processes pending signals, bypasses TSan modeling when sync/interceptor ignoring is active, and otherwise routes to the operation-specific `Atomic` method.
- Relaxed loads/stores take fast paths with only memory-access reporting plus raw atomic execution.
- Acquire/release and read-modify-write operations lock or read-lock a `SyncVar` from the metamap, then update thread clocks to model happens-before edges.
- CAS handles success and failure memory orders separately and downgrades semantics on failure as required by the standard.
- The Go-specific section wraps the same primitives with explicit `ThreadState`, call-site PCs, and runtime `FuncEntry`/`FuncExit`.

## Dependencies
- Sanitizer mutexes, placement new, and stack traces from sanitizer common.
- Runtime state and clocks from `tsan_rtl.h`.
- Public types and declarations from `tsan_interface.h`.
- Runtime flags from `tsan_flags.h`.

## Integration Points
- Compiler-emitted atomic instrumentation calls these exported symbols instead of the plain memory-access ABI.
- Go runtime integration uses the Go-specific wrappers in the `#else` section.
- The implementation depends on metamap synchronization objects shared with the rest of the TSan runtime.

## Risks
- The file is on a hot path and mixes correctness-sensitive standard-memory-order semantics with performance shortcuts.
- 16-byte accesses are deliberately approximated as 8-byte access size in parts of the model, which the comments acknowledge can miss obscure races.
- `OpFence::Atomic` is marked as not fully implemented, so fence-heavy code may rely on weaker modeling than the API shape suggests.
- Software 128-bit atomic emulation assumes instrumented-only access to those variables.

## Test/Build Signals
- Extensive target guards (`SANITIZER_GO`, `__TSAN_HAS_INT128`, `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_16`) show the file has many platform-specific build modes.
- The comment about `force_seq_cst_atomics` indicates runtime flags can deliberately alter semantics for testing or debugging.

