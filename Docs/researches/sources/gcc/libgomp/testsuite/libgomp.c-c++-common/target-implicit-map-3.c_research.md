# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-implicit-map-3.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `test_device`, `main`.
- OpenMP constructs under test: `target enter data`, `target`, `target exit data`.
- Representative map clauses: `map(default : pointer)`, `map(to:A)`, `map(default:pointer)`, `map(from:A)`, `map(to:B)`, `map(from:B)`.
- Important APIs/builtins: `omp_target_alloc`, `omp_target_free`, `omp_get_num_devices`, `__builtin_abort`, `fprintf`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `test_device` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `stdio.h`, `stdint.h`, `omp.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.
- `present`-clause tests intentionally trigger runtime errors in some paths, so harness output matching must stay aligned with libgomp diagnostics.

**Test/Build Signals**
- Harness directives: `fprintf (stderr, "Offloading devices exist\n");  /* { dg-output "Offloading devices exist(\n|\r\n|\r)" { target offload_device } } */`; `fprintf (stderr, "Only host fallback\n");        /* { dg-output "Only host fallback(\n|\r\n|\r)" { target { ! offload_device } } } */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
