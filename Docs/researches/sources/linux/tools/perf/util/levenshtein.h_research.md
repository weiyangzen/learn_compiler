# Research: sources/linux/tools/perf/util/levenshtein.h

## Purpose
Declares the weighted Levenshtein distance utility.

## Important APIs/Data Structures
Exports `levenshtein()` with parameters for swap, substitution, insertion, and deletion penalties.

## Control Flow
Callers pass two NUL-terminated strings and cost weights; implementation returns an integer distance.

## Dependencies
No local dependencies beyond include guards.

## Integration Points
Included by perf code that wants typo-tolerant matching or suggestions without depending on the implementation details.

## Risks
Callers need to understand that very long strings may be costly and that implementation allocation failure currently looks like zero distance.

## Test/Build Signals
Build signal is declaration/definition consistency with `levenshtein.c`. Unit tests should verify weighted costs match caller expectations.
