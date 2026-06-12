# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/task-detach-12.c

**Purpose**
Runtime test for detached task semantics, event fulfillment ordering, and task completion behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- OpenMP constructs under test: `parallel`, `task`.
- Important APIs/builtins: `omp_event_handle_t`, `omp_fulfill_event`, `__builtin_abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- The core behavior is driven by task creation and synchronization, so correctness depends on runtime ordering and completion semantics rather than sequential control flow.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `omp.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Exercises runtime scheduling and synchronization paths inside libgomp rather than only compiler front-end parsing.

**Risks**
- Task-order assumptions are easy to break when runtime scheduling changes, especially in detach or reduction cases with nested tasks.

**Test/Build Signals**
- Harness directives: `/* { dg-do run } */`; `/* { dg-options "-fopenmp" } */`; `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
