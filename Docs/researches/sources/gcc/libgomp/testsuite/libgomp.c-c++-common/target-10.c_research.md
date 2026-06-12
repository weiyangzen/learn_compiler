# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-10.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- File-scope or top-level state: `extern int v;`; `int v;`.
- OpenMP constructs under test: `declare target`, `end`, `target update`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.

**Dependencies**
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `/* { dg-do run } */`; `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
