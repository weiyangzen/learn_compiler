# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/atomic-19.c

## Purpose
Exhaustively tests integer-valued OpenMP `atomic compare` forms, including statement and expression syntax, `capture`, `update`, `weak`, and `fail(...)` modifiers. It is a broad semantics regression test for the newer compare-style atomic constructs.

## Important APIs / Data Structures
The file uses globals `x`, `w`, and `y`, helper `foo()` that conditionally exposes `y`, and a long series of `#pragma omp atomic` variants. There are no complex data structures; the API surface is the atomic pragma syntax itself.

## Control Flow
`main` walks through many compare-and-update scenarios, reading back `x` after each one to ensure the pragma performed exactly the intended compare, capture, and update behavior. Later cases use `foo()` or alternate result variables to prove that untaken branches execute correctly and that side effects occur only on the proper path.

## Dependencies
The test depends on OpenMP support for compare-style atomic directives and on C/C++ linkage for `abort`. It does not require extra headers beyond the builtin/extern declarations in the file.

## Integration Points
This is one of the strongest semantic signals in the atomic subset, complementing the floating-point version in `atomic-20.c` and the representation-sensitive equality test in `atomic-21.c`. It is primarily a compiler-lowering test with runtime-visible outcomes.

## Risks
The syntax surface is wide, so parsers or lowerers can mis-handle specific modifier orderings or branch forms while simpler atomic tests still pass. Some cases also rely on not evaluating helper expressions on the wrong branch, so code motion bugs are visible here.

## Test / Build Signals
The dense sequence of `atomic compare`, `capture`, `update`, `weak`, and `fail(...)` directives is the core signal. It is a run test that validates every step with explicit read-back checks.
