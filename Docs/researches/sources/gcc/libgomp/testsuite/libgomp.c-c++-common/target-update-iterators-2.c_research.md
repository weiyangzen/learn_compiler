# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-update-iterators-2.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `mkarray`, `main`.
- OpenMP constructs under test: `target enter data`, `target`, `target update`, `target exit data`.
- Representative map clauses: `map(alloc: x[ :DIM1])`, `map(iterator(i=0:DIM1)`, `map(from: expected)`, `map(present, alloc: x)`, `map(release: x[ :DIM1])`.
- Important APIs/builtins: `__builtin_abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `mkarray` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `stdlib.h`.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.
- `present`-clause tests intentionally trigger runtime errors in some paths, so harness output matching must stay aligned with libgomp diagnostics.

**Test/Build Signals**
- Harness directives: `/* { dg-do run } */`; `/* { dg-require-effective-target offload_device_nonshared_as } */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
