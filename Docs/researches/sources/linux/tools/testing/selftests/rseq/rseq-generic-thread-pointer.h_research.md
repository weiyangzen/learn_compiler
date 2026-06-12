# Research: sources/linux/tools/testing/selftests/rseq/rseq-generic-thread-pointer.h

## Purpose
This header provides the default implementation of `rseq_thread_pointer()` for architectures that can use the compiler's built-in thread pointer.

## Important APIs/Data Structures
The single API is `static inline void *rseq_thread_pointer(void)`, implemented as `__builtin_thread_pointer()`.

## Control Flow
There is no runtime branching. The function returns the current thread pointer when called by the rseq library.

## Dependencies
It depends on compiler support for `__builtin_thread_pointer()`. C++ consumers get `extern "C"` linkage guards.

## Integration Points
`rseq-thread-pointer.h` includes this header for architectures without a specialized implementation. `rseq.c` uses the function to compute `rseq_offset` for self-owned TLS registration.

## Risks
Compiler or architecture ABIs that do not support the builtin correctly need a specialized header instead. Wrong thread-pointer calculation would break all inline assembly references to the TLS rseq area.

## Test/Build Signals
Build failures indicate missing builtin support. Runtime failures would surface as invalid `rseq_offset`, registration failures, or mismatched CPU fields in basic rseq tests.
