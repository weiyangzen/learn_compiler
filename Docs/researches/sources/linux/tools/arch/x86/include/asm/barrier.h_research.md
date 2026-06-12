# Research: sources/linux/tools/arch/x86/include/asm/barrier.h

## Purpose
This tools header defines x86 memory barriers and 64-bit acquire/release helpers for Linux tools code.

## Important APIs/Data Structures
- On `__i386__`, `mb()`, `rmb()`, and `wmb()` emit locked add to stack memory.
- On `__x86_64__`, `mb()` emits `mfence`, `rmb()` emits `lfence`, `wmb()` emits `sfence`, and `smp_mb()` emits a locked add against stack memory.
- On x86_64, `smp_rmb()` and `smp_wmb()` are compiler barriers.
- `smp_store_release()` and `smp_load_acquire()` combine compiler barriers with `WRITE_ONCE`/`READ_ONCE`.

## Control Flow
Macros expand inline into fence or locked instructions. There are no runtime functions.

## Dependencies
Acquire/release helpers require `barrier()`, `READ_ONCE`, and `WRITE_ONCE` from Linux compiler headers.

## Integration Points
Perf ring buffers, lock-free structures, and generic synchronization code include this through architecture barrier paths.

## Risks
The i386 locked-add stack address and x86_64 `smp_mb()` stack displacement are low-level sequences that must remain valid for compiler/ABI assumptions. Compiler-only SMP read/write barriers rely on x86 memory ordering and should not be reused on weaker architectures.

## Test/Build Signals
Successful x86 tools builds and concurrent perf buffer tests are expected. Assembly inspection can confirm `mfence`/`lfence`/`sfence` or locked operations appear in the right configurations.
