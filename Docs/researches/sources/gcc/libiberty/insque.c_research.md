# Research: sources/gcc/libiberty/insque.c

## Purpose
Implements the traditional `insque`/`remque` doubly linked queue primitives.

## Important APIs/Data Structures
Exports `insque` and `remque`. The implicit required structure layout is a leading `q_forw`/`q_back` pair, represented locally by `struct qelem`.

## Control Flow
`insque` splices `elem` immediately after `pred` by updating four pointers. `remque` detaches `elem` by stitching its neighbors together.

## Dependencies
This file is self-contained and uses no allocation or external helpers.

## Integration Points
Useful for legacy codebases that expect these historical queue-manipulation APIs instead of custom list helpers.

## Risks
There is no validation of input pointers or list consistency, so misuse causes immediate memory corruption. The implementation also assumes `pred->q_forw` is valid on insertion.

## Test/Build Signals
No local tests are present. Any confidence has to come from container-level tests in callers.
