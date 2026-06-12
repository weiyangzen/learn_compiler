# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/DurationConversionCastCheck.cpp

## Purpose
`DurationConversionCastCheck.cpp` detects explicit casts around Abseil duration conversion calls and suggests the direct integer or floating conversion function.

## Important APIs/Data Structures
Important APIs are `registerMatchers()`, `check()`, `durationConversionFunction()`, `getScaleForDurationInverse()`, `getDurationInverseForScale()`, `isInMacro()`, and fix-it text extraction for the conversion argument.

## Control Flow
The matcher finds static, C-style, or functional casts whose source expression is a call to a duration conversion function. `check()` skips macro casts, maps the called conversion to a scale, and if an integer cast wraps a `ToDouble*` call it replaces the cast with the corresponding `ToInt64*` call; if a floating cast wraps a `ToInt64*` call it replaces it with `ToDouble*`.

## Dependencies
It depends on Clang cast expression classes, AST matchers, AST context, tooling fix-it helpers, optional scale lookup, and `DurationRewriter` maps.

## Integration Points
The check is registered as `abseil-duration-conversion-cast` and uses the shared duration inverse map also used by comparison rewrites.

## Risks
Only explicit casts are matched. The replacement strips the leading `::` from fully qualified function names by using `substr(2)`. Macro-origin casts are ignored to avoid unsafe edits.

## Test/Build Signals
Test signals include fixes from `(int64_t)absl::ToDoubleSeconds(d)` to `absl::ToInt64Seconds(d)`, floating casts around `ToInt64*`, no diagnostics for already matching cast/function pairs, and no macro edits.

