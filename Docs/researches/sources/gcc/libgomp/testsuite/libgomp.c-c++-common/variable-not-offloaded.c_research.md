# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/variable-not-offloaded.c

**Purpose**
Ensures host/device variable state reflects that a symbol is intentionally not offloaded.

**Important APIs/Data Structures**
- Entry points/helpers: `foo`, `main`.
- File-scope or top-level state: `int var;`.
- OpenMP constructs under test: `declare target`, `end`, `target`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `foo` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.

**Dependencies**
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the testsuite as a compile/link diagnostic check rather than a pure runtime check.
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `/* { dg-do link } */`; `/* { dg-excess-errors "lto1, mkoffload and lto-wrapper fatal errors" { target { offload_target_nvptx || offload_target_amdgcn } } } */`; `// { dg-additional-options "-Wno-deprecated-openmp" }`; `int var; /* { dg-error "variable 'var' has been referenced in offloaded code but hasn't been marked to be included in the offloaded code" "" { target { offload_target_nvptx || offload_target_amdgcn } } } */`.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
