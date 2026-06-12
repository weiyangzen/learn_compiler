# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-lowercase.cpp

## Purpose
This test verifies `modernize-loop-convert` range variable naming with `NamingStyle` set to `lower_case`.

## Important APIs/Data Structures
- RUN configures `modernize-loop-convert.NamingStyle: 'lower_case'`.
- Arrays `arr`, `nums`, and `nums_` exercise singularization and underscore handling.
- Expected fix checks validate generated lower-case variable names.

## Control Flow
Simple index loops are converted to range-for loops. The important flow is name derivation from container identifiers and collision handling for lower-case style.

## Dependencies
It uses the loop-convert input include path but primarily relies on local arrays and clang-tidy configuration.

## Integration Points
The file integrates the core loop conversion with naming-style option handling. It complements camel-back and upper-case naming tests.

## Risks
Regressions could produce mixed-case variables, preserve trailing underscores incorrectly, or collide with existing names.

## Test/Build Signals
The configured `%check_clang_tidy` RUN passes only if generated fixes match the lower-case naming expectations.
