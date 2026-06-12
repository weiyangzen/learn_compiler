# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/requires-unified-addr-1.c

**Purpose**
Validation of `#pragma omp requires` handling across translation units or device configurations, usually checking merge diagnostics or offload semantics.

**Important APIs/Data Structures**
- Entry points/helpers: `test_device`, `main`.
- OpenMP constructs under test: `requires`, `target enter data`, `target data`, `target`, `target exit data`.
- Representative map clauses: `map(q)`, `map(to:s)`, `map(tofrom:ptr2)`, `map(to: ptr1)`.
- Important APIs/builtins: `omp_target_alloc`, `omp_target_memcpy`, `omp_get_initial_device`, `omp_target_free`, `omp_get_num_devices`, `assert`, `fprintf`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `test_device` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Some cases are expected to stop during compilation or link-time offload merging, so the important control path is diagnostic emission rather than runtime execution.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `assert.h`, `omp.h`, `stdio.h`, `stdlib.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.
- Cross-translation-unit `requires` tests are sensitive to toolchain merge behavior and can fail with secondary linker/offload noise that hides the intended diagnostic.

**Test/Build Signals**
- Harness directives: `fprintf (stderr, "Offloading devices exist\n");  /* { dg-output "Offloading devices exist(\n|\r\n|\r)" { target offload_device } } */`; `fprintf (stderr, "Only host fallback\n");        /* { dg-output "Only host fallback(\n|\r\n|\r)" { target { ! offload_device } } } */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
