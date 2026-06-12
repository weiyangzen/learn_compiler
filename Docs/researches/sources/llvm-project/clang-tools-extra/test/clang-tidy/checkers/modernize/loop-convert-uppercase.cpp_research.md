# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-uppercase.cpp

## Purpose
This test verifies `modernize-loop-convert` range variable naming when `NamingStyle` is configured as `UPPER_CASE`.

## Important APIs/Data Structures
- RUN configures `modernize-loop-convert.NamingStyle: 'UPPER_CASE'`.
- Arrays `ARR`, `NUMS`, and `NUMS_` exercise uppercase derivation and underscore handling.
- `CHECK-FIXES` asserts uppercase range variable names.

## Control Flow
Simple loops over uppercase-named arrays are converted. The check derives element names from container names while preserving the requested naming style.

## Dependencies
It uses `%S/Inputs/loop-convert` include path and clang-tidy configuration parsing.

## Integration Points
This complements lower-case and camel-back naming tests, integrating loop conversion with generated identifier policy.

## Risks
Naming regressions can produce mixed-style identifiers, conflict with existing names, or mishandle trailing underscores.

## Test/Build Signals
The configured `%check_clang_tidy` run passes only if warnings and fixes use the expected upper-case names.
