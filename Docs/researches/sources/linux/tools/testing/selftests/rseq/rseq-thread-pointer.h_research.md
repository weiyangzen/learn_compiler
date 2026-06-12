# Research: sources/linux/tools/testing/selftests/rseq/rseq-thread-pointer.h

## Purpose
This dispatcher header selects the correct `rseq_thread_pointer()` implementation for the current architecture.

## Important APIs/Data Structures
The exported API is `rseq_thread_pointer()`, selected by including `rseq-x86-thread-pointer.h`, `rseq-ppc-thread-pointer.h`, `rseq-or1k-thread-pointer.h`, or `rseq-generic-thread-pointer.h`.

## Control Flow
Preprocessor branches choose x86, PPC, OR1K, or generic thread-pointer logic. There is no runtime dispatch.

## Dependencies
It depends on architecture predefines such as `__x86_64__`, `__i386__`, `__PPC__`, and `__or1k__`, and on the selected header being present.

## Integration Points
`rseq.c` includes this path through `rseq.h` support to calculate TLS offsets for the rseq ABI area. All self-owned registrations depend on this selection being correct.

## Risks
An unrecognized architecture falls back to the generic builtin, which is correct only if the compiler and ABI support it. Mis-selection causes bad `rseq_offset` and can break optimized assembly primitives.

## Test/Build Signals
Compile coverage confirms a thread-pointer implementation is available. Runtime signals include successful rseq registration and correct CPU readings in `basic_test`.
