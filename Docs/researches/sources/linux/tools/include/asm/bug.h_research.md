# Research: sources/linux/tools/include/asm/bug.h

## Purpose
Provides userspace-friendly warning macros matching kernel-style `WARN` APIs.

## Important APIs/data structures
`__WARN_printf`, `WARN`, `WARN_ON`, `WARN_ON_ONCE`, and `WARN_ONCE`.

## Control flow
Conditions are converted to booleans, checked with `unlikely`, and warnings are printed to `stderr`. The ONCE variants keep a static flag to suppress repeated emission while still returning the condition result.

## Dependencies
Includes `linux/compiler.h` for branch prediction and `stdio.h` for `fprintf`.

## Integration points
Used by tools code that includes `linux/bug.h` or architecture bug shims and expects warning expressions to return truth values.

## Risks
The static ONCE flags are not synchronized, so concurrent first warnings can race. Output goes to standard error rather than kernel logging.

## Test/build signals
Unit tests can assert return values and single-message behavior; build signals are warning-free expansion under GCC/Clang.
