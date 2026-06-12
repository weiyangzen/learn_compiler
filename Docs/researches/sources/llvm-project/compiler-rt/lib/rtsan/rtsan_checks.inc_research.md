# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_checks.inc

## Purpose
Lists RTSan suppression check kinds in macro form so multiple files can generate enums, string tables, and switch mappings from one source.

## Important APIs/Data Structures
Requires `RTSAN_CHECK` to be defined by the includer and expands two entries: `CallStackContains` mapped to `call-stack-contains`, and `FunctionNameMatches` mapped to `function-name-matches`.

## Control Flow
There is no runtime flow. Inclusion fails at preprocessing time if `RTSAN_CHECK` is not defined.

## Dependencies
Depends on including files to define `RTSAN_CHECK(Name, SummaryKind)` with the desired expansion.

## Integration Points
`rtsan_suppressions.cpp` includes this file to build the `ErrorType` enum, suppression type string array, and `ConvertTypeToFlagName` switch.

## Risks
Adding a check requires all macro expansion sites to support it. The comment says summary kind should be a string literal, and violating that would break suppression parser assumptions.

## Test/Build Signals
Build failures catch missing macro definitions or unsupported expansions. Suppression behavior tests should cover both listed suppression kinds when such tests are present.

