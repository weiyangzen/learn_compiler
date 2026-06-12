# Research: sources/linux/tools/testing/selftests/rseq/rseq-ppc-thread-pointer.h

## Purpose
This header provides the PowerPC thread pointer accessor used by the rseq library.

## Important APIs/Data Structures
`rseq_thread_pointer()` binds a register variable to `r13` on 64-bit PowerPC or `r2` on 32-bit PowerPC, then returns that register value.

## Control Flow
Compile-time `__powerpc64__` selection chooses the ABI register. There is no runtime branching.

## Dependencies
The header depends on PowerPC ABI conventions for the thread pointer register and compiler support for register variables.

## Integration Points
It is selected by `rseq-thread-pointer.h` when `__PPC__` is defined. `rseq.c` uses it to compute `rseq_offset` for the TLS rseq area.

## Risks
Using the wrong register would corrupt all TLS-relative rseq accesses. PPC ABI differences are handled only by the 32-bit versus 64-bit branch present here.

## Test/Build Signals
PowerPC build success confirms register-variable syntax. Runtime signals include successful registration and passing PPC rseq primitive tests.
