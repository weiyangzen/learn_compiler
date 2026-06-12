# Research: sources/gcc/libgomp/testsuite/libgomp.c/depend-10.c

## Purpose
Exercises OpenMP task dependence handling, using small task graphs and abort-based checks to ensure producer/consumer, anti-dependence, or shape-based dependence relationships are respected.

## Important APIs/Data Structures
The important structures are small scalars, arrays, or array sections that appear in `depend(in|out|inout: ...)` clauses and define the task graph. This file relies more on runtime/library calls or harness directives than on explicit `#pragma omp` syntax in the body. Notable dependencies visible at the source level are depend-5.c.

## Control Flow
Control flow is organized as small task-graph scenarios. Helpers create `parallel` + `single` regions, enqueue tasks with dependence edges, and assert that reads observe the ordering implied by those edges.

## Dependencies
Source-level includes: depend-5.c. Harness directives request: set-target-env-var OMP_NUM_THREADS "1".

## Integration Points
The task-dependence tests integrate parser, lowering, scheduler, and task-queue behavior: correct results require the compiler to encode the right dependence metadata and the runtime to honor it.

## Risks
Task dependence bugs can be timing-sensitive. Many scenarios force ordering with `taskwait` or single-thread settings, but scheduler changes could expose latent races or turn the test into a flaky reproducer.

## Test/Build Signals
Harness/build directives: set-target-env-var OMP_NUM_THREADS "1".
