# Research: sources/linux/tools/include/linux/args.h

## Purpose
Provides preprocessor helpers for variadic argument counting and token concatenation.

## Important APIs/data structures
`COUNT_ARGS`, `__COUNT_ARGS`, `__CONCAT`, and `CONCATENATE`.

## Control flow
Argument counting injects placeholders so the selected `_n` parameter becomes the count from 0 to 15. Concatenation uses a two-stage macro so inputs expand before token pasting.

## Dependencies
Standalone preprocessor header.

## Integration points
Useful for macro metaprogramming in kernel-derived tools headers that need arity selection or generated symbol names.

## Risks
Counts above 15 return the 16th argument behavior noted in the file. GNU variadic syntax is required.

## Test/build signals
Preprocessor compile tests should cover zero, one, many, and expanded-token concatenation cases.
