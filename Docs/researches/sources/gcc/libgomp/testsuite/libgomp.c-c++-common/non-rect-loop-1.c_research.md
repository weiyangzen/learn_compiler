# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/non-rect-loop-1.c

## Purpose
This file exercises OpenMP loop construct lowering, including non-rectangular iteration spaces in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is parallel for, teams, target, for, loop, and the validation style is abort-on-mismatch validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region and distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. OpenMP runtime APIs used directly are `omp_get_num_devices`. Directive coverage centers on `parallel for`, `teams`, `target`, `for`, and `loop`. Preprocessor hooks that shape the generated test include `DIM` and `N`. Support code relies on `__builtin_abort`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region and distributes work across OpenMP execution agents through parallel for, teams, target, for, loop. The final phase uses abort-on-mismatch validation to terminate on the first semantic mismatch.

## Dependencies
Direct includes are `<omp.h>`. The OpenMP runtime dependency is explicit through `omp.h` and libgomp entry points.

## Integration Points
No `dg-*` metadata is embedded in the file, so it relies on default testsuite compilation rules. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks and OpenMP runtime entry points declared in `omp.h`. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Loop-construct regressions often involve iteration-space flattening, non-rectangular bounds, or construct-specific ordered semantics. It also carries `PR middle-end/111017` as explicit bug provenance.

## Test/Build Signals
The primary signal is abort-on-mismatch validation. File-local evidence comes from abort-on-mismatch validation, while the surrounding harness interprets none to decide whether the case should run, only link, or only compile.
