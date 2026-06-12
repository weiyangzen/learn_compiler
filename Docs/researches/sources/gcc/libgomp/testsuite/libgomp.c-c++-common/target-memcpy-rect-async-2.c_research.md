# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-memcpy-rect-async-2.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- OpenMP constructs under test: `parallel`, `single`, `task`, `depobj(obj[0])`, `depobj(obj[1])`, `taskwait`.
- Important APIs/builtins: `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_target_alloc`, `omp_target_memcpy`, `omp_depend_t`, `omp_target_memcpy_rect_async`, `omp_target_free`, `abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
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
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
