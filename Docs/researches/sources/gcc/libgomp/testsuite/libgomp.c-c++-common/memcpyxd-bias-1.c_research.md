# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/memcpyxd-bias-1.c

## Purpose
This file exercises runtime memcpy helper behavior with biased or nontrivial offsets in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is target enter data, target exit data, target, and the validation style is explicit `assert` checks. Operationally, the test allocates working storage, enters at least one target/offload region, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. OpenMP runtime APIs used directly are `omp_get_initial_device`, `omp_get_device_num`, and `omp_target_memcpy_rect`. Directive coverage centers on `target enter data`, `target exit data`, and `target`. Preprocessor hooks that shape the generated test include `N`, `M`, `row_offset`, `row_length`, `col_offset`, and `col_length`. Support code relies on `assert`, `calloc`, and `free`.

## Control Flow
Execution starts in `main` It allocates working storage, then enters at least one target/offload region through target enter data, target exit data, target. The final phase uses explicit `assert` checks to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<stdlib.h>`, `<stdint.h>`, `<assert.h>`, and `<omp.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
Testsuite metadata includes `dg-do run`. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Offset-heavy memcpy coverage is aimed at arithmetic and alignment mistakes inside the runtime helper rather than front-end parsing problems.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite and explicit `assert` checks. File-local evidence comes from explicit `assert` checks, while the surrounding harness interprets dg-do run to decide whether the case should run, only link, or only compile.
