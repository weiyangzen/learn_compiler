# Research: sources/llvm-project/libcxx/test/support/template_cost_testing.h

## Purpose
Defines repetition macros for stress-testing template instantiation cost, compiler memory use, and compile-time behavior.

## Important APIs/Data Structures
Macros include `REPEAT_10`, `REPEAT_100`, `REPEAT_200`, `REPEAT_300`, `REPEAT_500`, `REPEAT_1000`, `REPEAT_5000`, and `REPEAT_10000`.

## Control Flow
Each macro expands its argument macro `DO_IT()` a fixed number of times by composition from smaller repeat macros.

## Dependencies
The header has no includes and is preprocessor-only.

## Integration Points
Template metaprogramming and compile-time performance tests include this file to create large, deterministic expansion counts.

## Risks
Large expansions can make diagnostics unwieldy and can dominate build time. `DO_IT` must be a macro-like callable with no required arguments.

## Test/Build Signals
Build time, memory use, and successful compilation are the intended signals rather than runtime behavior.
