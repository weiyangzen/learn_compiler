# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/task-reduction-6.c

**Purpose**
Runtime coverage for OpenMP task reduction and `in_reduction` behavior across nested task graphs.

**Important APIs/Data Structures**
- Entry points/helpers: `rbar`, `rbaz`, `foo`, `bar`, `baz`, `main`, `reduction`.
- File-scope or top-level state: `struct S { unsigned long long int s, t; };`; `struct S g = { 0, 7 };`; `struct S h = { 1, 5 };`.
- OpenMP constructs under test: `declare reduction`, `taskloop`, `task in_reduction`, `parallel`, `master`, `single`.
- Important APIs/builtins: `omp_out`, `omp_in`, `omp_priv`, `omp_orig`, `omp_get_num_threads`, `abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `rbar`, `rbaz`, `foo`, `bar`, `baz`, `reduction` set up reusable OpenMP regions or checks.
- The core behavior is driven by task creation and synchronization, so correctness depends on runtime ordering and completion semantics rather than sequential control flow.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `omp.h`, `stdlib.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.

**Integration Points**
- Exercises runtime scheduling and synchronization paths inside libgomp rather than only compiler front-end parsing.

**Risks**
- Task-order assumptions are easy to break when runtime scheduling changes, especially in detach or reduction cases with nested tasks.

**Test/Build Signals**
- Harness directives: `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
