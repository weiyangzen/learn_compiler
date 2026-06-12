# Research: sources/linux/scripts/Makefile.kmsan

## Purpose
`Makefile.kmsan` defines Kernel Memory Sanitizer compiler flags.

## Important APIs/data structures
It exports `CFLAGS_KMSAN`, starting with `-fsanitize=kernel-memory` and optionally adding `-fsanitize-memory-param-retval`.

## Control flow
The fragment conditionally extends the flag list when `CONFIG_KMSAN_CHECK_PARAM_RETVAL` is enabled, then exports it.

## Dependencies
It depends on compiler support for KMSAN and KMSAN configuration symbols.

## Integration points
`Makefile.lib` applies `CFLAGS_KMSAN` to selected kernel objects and may add `-mllvm -msan-disable-checks=1` where checks are disabled.

## Risks
KMSAN support is compiler-specific and expensive; incorrect application can break low-level code paths or produce unusable instrumentation.

## Test/build signals
Compile commands for KMSAN-enabled objects should include `-fsanitize=kernel-memory`.
