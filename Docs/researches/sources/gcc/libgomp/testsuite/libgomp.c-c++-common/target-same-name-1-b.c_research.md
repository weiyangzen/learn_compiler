# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-same-name-1-b.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `foo`, `bar`, `two`, `two_get_inc4_local_link`, `two_get_inc5_link_a`.
- File-scope or top-level state: `static int local_link = 55;`; `extern int decl_a_link;`.
- OpenMP constructs under test: `declare target`, `end`, `target`.
- Representative map clauses: `map(from:i)`, `map(from: res, res2)`.
- Important APIs/builtins: `__builtin_abort`.

**Control Flow**
- Helper routines such as `foo`, `bar`, `two`, `two_get_inc4_local_link`, `two_get_inc5_link_a` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `/* { dg-skip-if "" { *-*-* } } */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
