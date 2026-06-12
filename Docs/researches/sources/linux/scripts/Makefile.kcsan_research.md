# Research: sources/linux/scripts/Makefile.kcsan

## Purpose
`Makefile.kcsan` defines compiler flags for Kernel Concurrency Sanitizer instrumentation.

## Important APIs/data structures
It exports `CFLAGS_KCSAN`. The `cc-param` helper chooses GCC `--param` or Clang `-mllvm` backend-option syntax.

## Control flow
The file builds a TSan-based flag list, adds optional compiler parameters for read-before-write and volatile distinction, suppresses GCC TSan warnings, and disables function entry/exit instrumentation unless weak memory mode is enabled.

## Dependencies
It depends on KCSAN configuration, compiler support for `-fsanitize=thread`, and `cc-option`.

## Integration points
`Makefile.lib` applies `CFLAGS_KCSAN` to kernel objects selected by `KCSAN_SANITIZE` variables.

## Risks
KCSAN is not standard TSan; compiler warnings and unsupported backend params can create false positives or build noise if not filtered.

## Test/build signals
Instrumented object compile commands should include `-fsanitize=thread` and selected KCSAN backend parameters.
