# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/task-reduction-15.c

**Purpose**
Runtime coverage for OpenMP task reduction and `in_reduction` behavior across nested task graphs.

**Important APIs/Data Structures**
- Entry points/helpers: `init`, `merge`, `foo`, `main`.
- File-scope or top-level state: `struct S { int a, b, c[2]; };`.
- OpenMP constructs under test: `declare reduction`, `taskgroup task_reduction`, `task in_reduction`, `parallel`.
- Important APIs/builtins: `omp_out`, `omp_in`, `omp_priv`, `abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `init`, `merge`, `foo` set up reusable OpenMP regions or checks.
- The core behavior is driven by task creation and synchronization, so correctness depends on runtime ordering and completion semantics rather than sequential control flow.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.

**Integration Points**
- Exercises runtime scheduling and synchronization paths inside libgomp rather than only compiler front-end parsing.

**Risks**
- Task-order assumptions are easy to break when runtime scheduling changes, especially in detach or reduction cases with nested tasks.

**Test/Build Signals**
- Harness directives: `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
