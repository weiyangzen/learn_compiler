# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-imperfect3.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `f1`, `f2`, `g1`, `g2`, `s1`, `main`.
- File-scope or top-level state: `static int f1count[3], f2count[3];`; `static int g1count[3], g2count[3];`.
- OpenMP constructs under test: `declare target`, `atomic`, `target parallel`.
- Representative map clauses: `map(always, tofrom:f1count, f2count, g1count, g2count)`.
- Important APIs/builtins: `abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `f1`, `f2`, `g1`, `g2`, `s1` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `/* { dg-do run } */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
