# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count-counting-enum-suffixes.cpp

## Purpose
This fixture tests suffix-based counting enum recognition for `bugprone-tagged-union-member-count`.

## Important APIs/Data Structures
It defines typedefed `Union4`/`union4`, `TaggedUnionWithCounterCountSuffix`, and `TaggedUnionWithCounterSizeSuffix`.

## Control Flow
The checker inspects declarations only. `twc_count` and `twc_size` are discounted as counter constants, leaving three effective tags for a four-member union.

## Dependencies
The RUN line configures `CountingEnumSuffixes: "count;size"` with the heuristic enabled.

## Integration Points
It validates suffix matching and option parsing for enum-count heuristics.

## Risks
Suffix matching can collide with ordinary enumerator names. The fixture protects expected behavior for configured suffixes.

## Test/Build Signals
Passing means diagnostics reflect suffix-filtered tag counts.
