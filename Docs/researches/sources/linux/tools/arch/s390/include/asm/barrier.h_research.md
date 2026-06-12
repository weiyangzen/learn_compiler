# Research: sources/linux/tools/arch/s390/include/asm/barrier.h

## Purpose
This tools header implements s390 memory barriers and acquire/release helpers using the architecture branch-on-condition serialization instruction.

## Important APIs/Data Structures
- `__ASM_BARRIER` is `bcr 14,0` when `CONFIG_HAVE_MARCH_Z196_FEATURES` is set, otherwise `bcr 15,0`.
- `mb()` emits `__ASM_BARRIER` with a memory clobber.
- `rmb()` and `wmb()` alias `mb()`.
- `smp_store_release()` uses a compiler barrier then `WRITE_ONCE`.
- `smp_load_acquire()` uses `READ_ONCE` then a compiler barrier.

## Control Flow
The barrier macros expand inline at call sites. Compile-time configuration selects the exact `bcr` form.

## Dependencies
The acquire/release macros require `barrier()`, `READ_ONCE`, and `WRITE_ONCE` from Linux tools compiler headers. Assembly requires an s390 assembler.

## Integration Points
Generic tools synchronization code includes this header for s390 builds, especially perf ring-buffer access.

## Risks
The fast `bcr 14,0` path depends on CPU feature configuration. Incorrect configuration can weaken ordering or lose checkpoint synchronization expectations.

## Test/Build Signals
Successful s390 tools builds and concurrency tests are expected. Assembly inspection should confirm the intended `bcr` variant.
