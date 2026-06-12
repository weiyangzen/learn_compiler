# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-1.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `fn1`, `tgt`, `fn2`, `fn3`, `fn4`, `main`.
- File-scope or top-level state: `int tgtv = 6;`.
- OpenMP constructs under test: `declare target`, `atomic`, `end`, `target data`, `target`, `teams`, `distribute`, `parallel for`, `target update`.
- Representative map clauses: `map(to: b)`, `map(tofrom: c, s)`, `map(to: b, c)`, `map(tofrom:s)`, `map(to: b, c[0:x], d[x:x])`, `map(to:p[x:64 + (x & 31)`.
- Important APIs/builtins: `abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `fn1`, `tgt`, `fn2`, `fn3`, `fn4` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
