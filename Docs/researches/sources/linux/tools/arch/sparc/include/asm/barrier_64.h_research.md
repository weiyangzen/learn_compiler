# Research: sources/linux/tools/arch/sparc/include/asm/barrier_64.h

## Purpose
This SPARC64 tools header defines memory barriers while working around Spitfire erratum 51. It provides a safe membar sequence plus acquire/release helpers.

## Important APIs/Data Structures
- `membar_safe(type)` places `membar` in a predicted-taken branch delay slot to avoid the documented erratum sequence.
- `mb()` uses `membar_safe("#StoreLoad")`.
- `rmb()` and `wmb()` are compiler memory barriers because the kernel runs in TSO and many chips are stronger than the base model.
- `smp_store_release()` and `smp_load_acquire()` use `barrier()`, `WRITE_ONCE`, and `READ_ONCE`.

## Control Flow
Barrier macros expand inline. `membar_safe()` executes a branch-always sequence with the memory barrier in the delay slot, then falls through.

## Dependencies
The acquire/release helpers require generic compiler helpers. Assembly requires SPARC64 syntax for `ba,pt`, `%xcc`, and `membar`.

## Integration Points
`asm/barrier.h` includes this file for SPARC64 builds. Generic synchronization and perf ring-buffer code rely on these barriers.

## Risks
The erratum workaround is sequence-sensitive; simplifying the assembly could reintroduce hangs on affected CPUs. TSO assumptions justify lightweight `rmb()`/`wmb()` but must remain valid for supported SPARC64 tools targets.

## Test/Build Signals
Successful SPARC64 assembly and concurrency tests are expected. Assembly inspection should preserve the branch-delay-slot `membar` sequence.
