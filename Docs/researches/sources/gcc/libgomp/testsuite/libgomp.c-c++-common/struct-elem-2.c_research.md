# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/struct-elem-2.c

**Purpose**
Verifies mapping and access of structure elements in offloaded regions, including unified/shared-memory variants where applicable.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- OpenMP constructs under test: `target enter data`, `target exit data`.
- Representative map clauses: `map(alloc: s.a, s.b, s.c, s.d)`, `map(alloc: s.c)`, `map(alloc: s.b, s.d)`, `map(alloc: s.a, s.c, s.b)`, `map(release: s.a)`, `map(release: s.d)`.
- Important APIs/builtins: `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_target_is_present`, `abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `omp.h`, `stdlib.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.
- `present`-clause tests intentionally trigger runtime errors in some paths, so harness output matching must stay aligned with libgomp diagnostics.

**Test/Build Signals**
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
