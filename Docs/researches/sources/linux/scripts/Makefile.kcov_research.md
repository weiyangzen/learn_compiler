# Research: sources/linux/scripts/Makefile.kcov

## Purpose
`Makefile.kcov` defines C and Rust flags for KCOV coverage instrumentation.

## Important APIs/data structures
It exports `CFLAGS_KCOV` and `RUSTFLAGS_KCOV`, with optional comparison tracing controlled by `CONFIG_KCOV_ENABLE_COMPARISONS`.

## Control flow
The fragment appends sanitizer coverage flags for trace-pc and optionally trace-cmp. Rust flags configure the sancov module pass and LLVM sanitizer coverage arguments.

## Dependencies
It depends on compiler support for sanitizer coverage and KCOV configuration.

## Integration points
`Makefile.lib` applies these flags to opted-in objects via `KCOV_INSTRUMENT` controls and global KCOV settings.

## Risks
Coverage flags can be incompatible with some compiler versions or special low-level objects, so instrumentation must remain opt-out capable.

## Test/build signals
Instrumented compile commands should include `-fsanitize-coverage=trace-pc` and optional comparison coverage flags.
