# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-cdtor-1.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `initHD1`, `initHD2`, `finiHD1`, `finiHD2`, `initH1`, `finiH2`, `main`.
- OpenMP constructs under test: `declare target`, `end`, `target`.
- Representative map clauses: `map(c)`.
- Important APIs/builtins: `omp_is_initial_device`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `initHD1`, `initHD2`, `finiHD1`, `finiHD2`, `initH1`, `finiH2` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.

**Dependencies**
- Headers: `omp.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `// { dg-additional-options "-Wno-deprecated-openmp" }`; `{ dg-output {init[^,]+, 1[\r\n]+} }`; `{ dg-output {main:1, 1[\r\n]+} }`; `{ dg-output {initHD[^,]+, 0[\r\n]+} { target offload_device } }`; `{ dg-output {main:2, 1[\r\n]+} { target { ! offload_device } } }`; `{ dg-output {main:2, 0[\r\n]+} { target offload_device } }`; `{ dg-output {main:3, 1[\r\n]+} { target  { ! offload_device } } }`; `{ dg-output {main:3, 0[\r\n]+} { target offload_device } }`.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
