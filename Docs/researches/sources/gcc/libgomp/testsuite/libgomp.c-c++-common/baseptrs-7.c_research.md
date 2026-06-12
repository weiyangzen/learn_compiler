# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/baseptrs-7.c

## Purpose
Exercises target mapping and data association for an `int **` matrix with sectioned pointee mappings. It checks that repeated enter-data, target-data, and direct target operations on slices of pointed-to rows compose correctly.

## Important APIs / Data Structures
The main data is a heap-allocated `int **a` with 32 separately allocated rows. The OpenMP surface includes `target enter data map(a, a[2:30])`, per-row section mapping `map(a[i][j:n])`, nested `target data`, and a final `target map(a[i][j:n])` inside a broader `map(a, a[0:32])`.

## Control Flow
For each row from 2 through 31, `main` performs three distinct target-based increment sequences over the section `[j, j+n)`, using different data-region shapes each time. It finally checks that only the intended rows and columns were incremented, and that each targeted cell was incremented exactly three times.

## Dependencies
It depends on `<stdlib.h>` and `<assert.h>`, plus OpenMP target support for pointer-section mapping. No helper headers or special runtime APIs are required.

## Integration Points
This is the most section-heavy base-pointer case in the subset and complements `baseptrs-6.c` by using a true double-pointer graph rather than a fixed array of pointers. It primarily tests compiler/runtime mapping semantics.

## Risks
Pointer-section association is error-prone because the runtime must preserve both the base `a` mapping and the per-row mapped slices across multiple scopes. Off-by-one mistakes in section bounds would be visible here because untouched cells are asserted to remain zero.

## Test / Build Signals
The repeated mix of `target enter data`, `target data`, and direct `target` clauses over the same slice is the key signal. The final full-matrix assertion gives a strong end-to-end correctness check.
