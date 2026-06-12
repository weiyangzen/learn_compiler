# Research: sources/gcc/libgomp/testsuite/libgomp.c/depend-2.c

## Purpose
Exercises OpenMP task dependence handling, using small task graphs and abort-based checks to ensure producer/consumer, anti-dependence, or shape-based dependence relationships are respected.

## Important APIs/Data Structures
The important structures are small scalars, arrays, or array sections that appear in `depend(in|out|inout: ...)` clauses and define the task graph. Principal OpenMP constructs are parallel private (i); single nowait; task depend(out: a[i * 8 : 4]); task depend(out: p[i * 8 : 2]); task depend(out: x); task depend(in: a[i * 8 : 4]) depend(inout: a[i * 8 + 4 : 2]) depend(in: a[0 : 4]) depend(in: x); ... . Notable dependencies visible at the source level are stdlib.h, unistd.h.

## Control Flow
Control flow is organized as small task-graph scenarios. Helpers create `parallel` + `single` regions, enqueue tasks with dependence edges, and assert that reads observe the ordering implied by those edges.

## Dependencies
Source-level includes: stdlib.h, unistd.h.

## Integration Points
The task-dependence tests integrate parser, lowering, scheduler, and task-queue behavior: correct results require the compiler to encode the right dependence metadata and the runtime to honor it.

## Risks
Task dependence bugs can be timing-sensitive. Many scenarios force ordering with `taskwait` or single-thread settings, but scheduler changes could expose latent races or turn the test into a flaky reproducer.

## Test/Build Signals
Runtime validation is mostly inline through `abort`, `__builtin_abort`, or `assert`, so any semantic mismatch terminates the test immediately.
