# Research: sources/linux/include/linux/args.h

## Purpose
This header provides small preprocessor utilities for counting variadic macro arguments and concatenating expanded macro parameters.

## Important APIs and Data Structures
`COUNT_ARGS(X...)` counts up to fifteen variadic arguments by forwarding to `__COUNT_ARGS()`. `CONCATENATE(a, b)` concatenates two macro-expanded parameters through the two-level `__CONCAT()` helper.

## Control Flow
There is no runtime flow. The preprocessor positions placeholder arguments so `_n` resolves to the count, and two-level concatenation allows macro arguments to expand before token pasting.

## Dependencies
The file has no includes. It depends only on GNU C variadic macro behavior, including the `, ##X` empty-argument extension.

## Integration Points
The macros support other macro-heavy interfaces such as `arm-smccc.h`, where argument counts select generated register declaration and constraint macros.

## Risks
`COUNT_ARGS()` only counts reliably through fifteen arguments; more arguments return the sixteenth argument position rather than a real count. The GNU empty-argument extension may not be portable outside the kernel toolchain assumptions. Token pasting can generate invalid identifiers if callers pass unsuitable tokens.

## Test and Build Signals
Build signals are macro users expanding to the expected helper names. Compile-time failures in variadic macro users usually reveal count or concatenation mistakes.
