# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/mode-transitions.c

## Purpose
Miscellaneous test cases for gang/worker/vector mode transitions. Each subtest exercises a different control-flow shape to ensure the runtime preserves correct execution semantics while switching partition modes.

## Important APIs and Data Structures
OpenACC directives used here: `#pragma acc parallel copy(n, arr)`, `#pragma acc loop vector`, `#pragma acc loop gang(static:*)`, `#pragma acc loop gang`, `#pragma acc loop gang vector`, `#pragma acc parallel copy(n)`, `#pragma acc parallel copy(arr)`, `#pragma acc parallel copyout(fizz, buzz, fizzbuzz)`, ....
OpenACC runtime calls `acc_on_device`.
Key compile-time constants/macros: `N`.

## Control Flow
The file defines helper routines `t1`, `num_gangs`, `t2`, `t3`, `t4`, `t5`, `t6`, `t7`, `assert`, `t8`, `t9`, `t10`, ..., and `main` drives the end-to-end test sequence. Multiple helper tests cover transitions between sequential, gang, worker, and vector modes; each helper prepares arrays, runs a region, and asserts that control flow and data effects survive the transition. Validation is mostly expressed through `assert`, so the program stops at the first broken invariant.

## Dependencies
Direct includes: `<assert.h>`, `<stdbool.h>`, `<stdlib.h>`, `<math.h>`, `<openacc.h>`.

## Integration Points
The test binds compiler-generated control flow to runtime execution-state transitions between gang, worker, and vector modes.

## Risks
Expected coordinates assume a specific partitioning policy; backend-specific caps such as reduced worker counts or disabled vector partitioning can legitimately change the observed layout if guards are wrong.

## Test/Build Signals
Extra compile/offload options: `-Wopenacc-parallelism`. Compiler-side notes, warnings, or optimization markers are part of the test oracle, not just the runtime result.
