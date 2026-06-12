# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/tagged-union-member-count-counting-enum-prefixes-and-suffixes.cpp

## Purpose
This fixture tests combined prefix and suffix configuration for identifying counting enum constants in `bugprone-tagged-union-member-count`.

## Important APIs/Data Structures
It defines `Union3`, `Union4`, `TaggedUnionPrefixAndSuffixMatch`, `TaggedUnionOnlyPrefixMatch`, and `TaggedUnionOnlySuffixMatch`.

## Control Flow
There is no runtime flow. The checker discounts only the last enum constant when it matches configured prefix `last` or suffix `count`, then compares the adjusted tag count to `Union3` or `Union4`.

## Dependencies
The RUN line supplies prefix and suffix options for the counting-enum heuristic.

## Integration Points
It validates simultaneous option parsing and name matching for counting enum constants.

## Risks
Prefix and suffix filters can overlap or hide legitimate tag values. The checker must apply them deterministically.

## Test/Build Signals
Passing means expected tagged-union diagnostics account for both configured prefixes and suffixes.
