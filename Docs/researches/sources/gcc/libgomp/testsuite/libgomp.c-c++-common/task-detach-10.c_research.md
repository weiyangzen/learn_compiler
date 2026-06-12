# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/task-detach-10.c

**Purpose**
Runtime test for detached task semantics, event fulfillment ordering, and task completion behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- OpenMP constructs under test: `target`, `parallel`, `taskgroup`, `single`, `task detach`, `atomic`, `task`.
- Representative map clauses: `map(tofrom: x, y, z)`, `map(from: thread_count)`.
- Important APIs/builtins: `omp_event_handle_t`, `omp_get_num_threads`, `omp_fulfill_event`, `assert`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- The core behavior is driven by task creation and synchronization, so correctness depends on runtime ordering and completion semantics rather than sequential control flow.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `omp.h`, `assert.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.
- Exercises runtime scheduling and synchronization paths inside libgomp rather than only compiler front-end parsing.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.
- Task-order assumptions are easy to break when runtime scheduling changes, especially in detach or reduction cases with nested tasks.

**Test/Build Signals**
- Harness directives: `/* { dg-do run } */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
