# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_compare_impl.inc

## Purpose
Provides the shared soft-float comparison template used by the listed single, double, and quad comparison wrappers.

## Important APIs/Data Structures
Defines `__unordXf2__`, `__lesf2`-style ordered-less/equal behavior through generic `fp_t`/`rep_t` operations selected by precision macros.

## Control Flow
The comparison strips signs and payloads, detects NaNs as unordered, treats positive and negative zero as equal, and otherwise compares sign plus magnitude to return libgcc predicate-specific result codes.

## Dependencies
Depends on `fp_lib.h` and precision macros from the including file.

## Integration Points
Included by `comparesf2.c`, `comparedf2.c`, and `comparetf2.c` in this work item.

## Risks
Return-code conventions differ by wrapper, so the template must preserve exact predicate semantics. NaN and signed-zero handling are the highest-risk cases.

## Test/Build Signals
Build signal is successful inclusion under each precision macro. Tests should compare all predicate wrappers over NaNs, infinities, signed zeros, equal values, and opposite signs.
