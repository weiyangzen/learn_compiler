# Research: sources/linux/tools/testing/selftests/rseq/rseq-or1k-thread-pointer.h

## Purpose
This header implements the OpenRISC thread pointer accessor for rseq.

## Important APIs/Data Structures
`rseq_thread_pointer()` copies register `r10` to a C variable with `l.or` and returns it.

## Control Flow
There is no runtime branching; the inline assembly always reads the OR1K thread register.

## Dependencies
The header depends on OpenRISC ABI convention that `r10` holds the thread pointer and on assembler support for `l.or`.

## Integration Points
`rseq-thread-pointer.h` selects this file for `__or1k__`. `rseq.c` then uses it to compute the offset of the TLS ABI area.

## Risks
Any ABI change or compiler constraint issue around `r10` would make `rseq_offset` invalid. The header has no C++ linkage guard unlike the generic/x86/PPC versions.

## Test/Build Signals
OR1K build success checks assembler syntax. Runtime registration and per-CPU primitive tests validate the computed TLS base indirectly.
