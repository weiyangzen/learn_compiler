# Research: sources/linux/tools/testing/selftests/rseq/rseq-x86-thread-pointer.h

## Purpose
This header implements x86-specific access to the current thread pointer for rseq TLS offset calculation.

## Important APIs/Data Structures
`rseq_thread_pointer()` uses `__builtin_thread_pointer()` with GCC 11.1 or newer. Older compilers fall back to inline assembly reading `%fs:0` on x86_64 or `%gs:0` on i386.

## Control Flow
Compile-time checks select builtin or inline assembly implementation. The runtime function simply returns the thread pointer.

## Dependencies
The header depends on `<features.h>` for `__GNUC_PREREQ` and on x86 TLS segment conventions.

## Integration Points
It is selected by `rseq-thread-pointer.h` on x86. `rseq.c` uses the result to compute `rseq_offset`, and `rseq-x86-bits.h` uses that offset in segment-relative assembly references.

## Risks
Incorrect segment selection breaks every optimized x86 rseq primitive. The fallback is compiler-version sensitive and assumes conventional Linux TLS layout.

## Test/Build Signals
Successful x86 builds verify the selected implementation compiles. Runtime validation comes from rseq registration and CPU checks, especially x86 primitives that dereference the ABI through `rseq_offset`.
