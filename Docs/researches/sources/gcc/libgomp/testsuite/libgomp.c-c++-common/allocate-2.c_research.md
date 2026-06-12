# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/allocate-2.c

## Purpose
Checks that `allocate` clauses may use allocator- and alignment-selecting expressions, and that those expressions are evaluated in the expected way. It is a compact expression-evaluation sanity test for clause syntax.

## Important APIs / Data Structures
The helper functions are `allocator(omp_allocator_handle_t)` and `align(int)`, both intentionally aborting unless the global `zero` keeps the branch predictable. The OpenMP surface under test is `#pragma omp parallel ... allocate (allocator (...): x) allocate (align (...): y)`.

## Control Flow
`main` enters a two-thread parallel region with `x` and `y` as `firstprivate` variables and allocation clauses driven by function calls. Threads verify that the values were copied correctly and that `y`'s address satisfies the requested 16-byte alignment, while the helper functions guarantee the clause expressions are actually evaluated.

## Dependencies
It depends on `<omp.h>`, `<stdlib.h>`, and `<stdint.h>`, plus compiler support for clause expressions in `allocate`. There are no extra runtime APIs beyond the allocator handle constant.

## Integration Points
This test complements the broader `allocate-1.c` and `allocate-3.c` integration tests by isolating expression parsing and evaluation in the clause syntax. It is more about compiler lowering than allocator runtime complexity.

## Risks
Because the helper functions abort on the wrong branch, any mis-evaluation is immediately fatal. The test is narrow, though, so it does not cover interactions with tasks, reductions, or teams.

## Test / Build Signals
The two custom helper functions are the key signal that the test is exercising clause expressions, not just literal handles and alignments. It is a simple run test under the standard harness.
