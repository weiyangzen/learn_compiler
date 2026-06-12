# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/ptr-attach-1.c

**Purpose**
Checks pointer attachment and mapped-pointer identity rules during target data mapping.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- File-scope or top-level state: `int *gp;`.
- OpenMP constructs under test: `declare target`, `end`, `target`.
- Representative map clauses: `map(ptr, ptr[ :N])`, `map(s, s.ptr[ :N])`, `map(gp[ :N])`.
- Important APIs/builtins: `abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `stdlib.h`.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `#pragma omp declare target // { dg-warning "use of 'omp declare target' as a synonym for 'omp begin declare target' has been deprecated since OpenMP 5.2 \\\[-Wdeprecated-openmp\\\]" }`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
