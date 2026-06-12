# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/kernels-parallel-loop-data-enter-exit.c

## Purpose
This run test checks that data introduced with `enter data` can be shared cleanly between `kernels` and `parallel` constructs before being copied out with `exit data`.

## Important APIs/Data Structures
Local functions: `main`. Key OpenACC directives here are `#pragma acc enter data create (a[0:N], b[0:N], c[0:N])`, `#pragma acc kernels present (a[0:N])`, `#pragma acc parallel present (b[0:N])`, `#pragma acc loop`, `#pragma acc kernels present (a[0:N], b[0:N], c[0:N])`, `#pragma acc exit data copyout (a[0:N], b[0:N], c[0:N])`. Direct includes in this file are `#include <stdlib.h>`.

## Control Flow
`main` creates device mappings for `a`, `b`, and `c`, fills `a` inside a `kernels` region, fills `b` inside a `parallel` plus `loop` region, then combines both in another `kernels` region before a single `exit data copyout`.

## Dependencies
Compile-time dependencies are the listed headers `<stdlib.h>`.

## Integration Points
The main integration point is libgomp's device mapping table: these tests rely on mappings created in one directive or API call being visible to later compute, update, or teardown operations. The file deliberately compares or mixes `kernels` and `parallel` execution paths, so it integrates multiple OpenACC lowering pipelines in one test.

## Risks
The integration risk is inconsistent present-table handling between `kernels` and `parallel` when they consume the same unstructured data mappings.

## Test/Build Signals
Runtime success means the copied-back `c` array equals the elementwise sum of the earlier `a` and `b` fills. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
