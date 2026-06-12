# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-is-accessible-1.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `main`, `device`, `map`.
- OpenMP constructs under test: `target`.
- Representative map clauses: `map(alloc: shared_mem)`, `map(from:heap_accessible)`, `map(from:stack_accessible)`.
- Important APIs/builtins: `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_target_is_accessible`, `omp_initial_device`, `__builtin_abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `device`, `map` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `omp.h`, `stdint.h`, `stdlib.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
