# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/critical-hint-2.c

## Purpose
Checks that valid `critical hint(...)` clauses are lowered to the expected numeric hint values in GCC's original tree dump. It is a dump-inspection companion to the compile-diagnostic coverage in `critical-hint-1.c`.

## Important APIs / Data Structures
The file uses several valid `#pragma omp critical` directives with named hints and relies on `dg-final { scan-tree-dump-times ... }` directives to inspect the resulting tree. The important "data" is the mapping from symbolic hint names to numeric values such as 0, 1, 2, 4, 8, and 10.

## Control Flow
`example_criticial` contains a trivial `parallel for` loop with multiple critical regions. The executable behavior is irrelevant; the build harness compiles with `-fdump-tree-original` and then scans the dump for exactly one occurrence of each expected lowered hint form.

## Dependencies
It depends on `<omp.h>` plus GCC dump support and DejaGNU scan directives. No runtime libgomp behavior is being tested.

## Integration Points
This is a front-end validation test rather than a runtime test. It complements `critical-hint-1.c` by verifying accepted hint clauses are not only parsed but also encoded correctly in the compiler IR.

## Risks
Dump-based tests are brittle if IR printing changes even when semantics stay the same. The file also assumes the symbolic-hint-to-integer mapping remains stable at the dump level.

## Test / Build Signals
The `dg-additional-options "-fdump-tree-original"` and trailing `scan-tree-dump-times` directives are the defining signals. This is a compile/dump inspection test, not a run test.
