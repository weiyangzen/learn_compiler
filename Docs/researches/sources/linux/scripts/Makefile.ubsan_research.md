# Research: sources/linux/scripts/Makefile.ubsan

## Purpose
`Makefile.ubsan` defines Undefined Behavior Sanitizer compiler flags for kernel builds.

## Important APIs/data structures
It exports `CFLAGS_UBSAN` and `CFLAGS_UBSAN_INTEGER_WRAP`, based on configured UBSAN checks such as bounds, alignment, enum, bool, shift, unreachable, signed overflow, and integer wrap behavior.

## Control flow
The file appends sanitizer flags according to config symbols and separates integer-wrap instrumentation into its own exported variable. `Makefile.lib` later applies these flags to objects selected by `UBSAN_SANITIZE` and `UBSAN_INTEGER_WRAP`.

## Dependencies
It depends on compiler support for the selected `-fsanitize=` options and config symbols enabling each check.

## Integration points
Object-level UBSAN selection is handled in `Makefile.lib`, while this file is the source of the actual flag strings.

## Risks
Some UBSAN checks are too noisy or unsuitable for low-level code. Integer wrap instrumentation has separate selection semantics to avoid unexpected global behavior.

## Test/build signals
UBSAN builds should show configured `-fsanitize=` flags on selected objects and omit them for opted-out files.
