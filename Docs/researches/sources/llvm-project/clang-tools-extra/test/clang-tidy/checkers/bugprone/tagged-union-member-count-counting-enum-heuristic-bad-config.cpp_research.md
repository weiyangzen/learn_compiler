# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count-counting-enum-heuristic-bad-config.cpp

## Purpose
This fixture tests invalid configuration handling for `bugprone-tagged-union-member-count` when counting-enum name filters are set while the heuristic is disabled.

## Important APIs/Data Structures
The file intentionally contains no tagged-union declarations. Its RUN config sets `EnableCountingEnumHeuristic: false`, `CountingEnumSuffixes: "count"`, and `CountingEnumPrefixes: "last"`.

## Control Flow
There is no runtime flow. FileCheck expects two configuration warnings: prefixes are set while the heuristic is disabled, and suffixes are set while the heuristic is disabled.

## Dependencies
The test depends on `%check_clang_tidy` or `clang-tidy` invocation with a malformed check option for the counting-enum heuristic.

## Integration Points
It integrates with checker option validation and diagnostics for configuration errors.

## Risks
Bad configuration must not crash the checker or silently fall back to a misleading default.

## Test/Build Signals
Passing means the configured invalid option is rejected with the expected diagnostic behavior.
