# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count-counting-enum-prefixes.cpp

## Purpose
This fixture tests prefix-based counting enum recognition for `bugprone-tagged-union-member-count`.

## Important APIs/Data Structures
It defines `Union4`, `TaggedUnionWithMaxsizeAsCounterPrefix`, and `TaggedUnionWithLastAsCounterPrefix`.

## Control Flow
Declarations trigger diagnostics after `maxsizetwc` and `lasttwc` are treated as counting enum constants, leaving three effective tags for a four-member union.

## Dependencies
The RUN line configures `CountingEnumPrefixes: "maxsize;last"` with the heuristic enabled.

## Integration Points
It validates option parsing and prefix matching in enum-count calculation.

## Risks
Over-broad prefixes can remove real tags. Under-broad matching can leave common count sentinels in the tag count.

## Test/Build Signals
Passing means warning expectations align with prefix-filtered enum counts.
