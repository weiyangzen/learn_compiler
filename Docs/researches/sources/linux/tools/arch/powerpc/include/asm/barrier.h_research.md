# Research: sources/linux/tools/arch/powerpc/include/asm/barrier.h

## Purpose
This tools header provides PowerPC memory barrier primitives for Linux tools. It mirrors kernel barrier semantics for full memory ordering and, on 64-bit PowerPC, acquire/release helper macros.

## Important APIs/Data Structures
- `mb()`, `rmb()`, and `wmb()` emit `sync` with a memory clobber.
- On `__powerpc64__`, `smp_lwsync()` emits `lwsync`.
- `smp_store_release(p, v)` uses `smp_lwsync()` followed by `WRITE_ONCE`.
- `smp_load_acquire(p)` reads with `READ_ONCE` followed by `smp_lwsync()`.

## Control Flow
Macros expand at call sites into inline assembly and ordered loads/stores. There is no separate runtime function.

## Dependencies
The release/acquire macros require `WRITE_ONCE`, `READ_ONCE`, and `typeof` support from the broader Linux tools headers. The assembly requires a PowerPC assembler supporting `sync` and `lwsync`.

## Integration Points
Perf ring buffers, lock-free queues, and shared synchronization code include this through generic barrier paths.

## Risks
Using `sync` for all full barriers is conservative but potentially expensive. The `smp_*` acquire/release helpers exist only for `__powerpc64__`; 32-bit builds need generic fallback coverage elsewhere.

## Test/Build Signals
Successful PowerPC tools builds and concurrency tests for perf data buffers are the relevant signals. Assembly output should contain `sync` or `lwsync` as expected.
