# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-link-2.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `f`, `g`, `main`.
- File-scope or top-level state: `int arr[15] = {1,2,3,4,5,6,7,8,9,10,11,12,13,14,15};`.
- OpenMP constructs under test: `declare target`, `begin`, `end`, `target enter data`, `target`, `target exit data`.
- Representative map clauses: `map(arr[5:10])`, `map(from: res)`, `map(from: res2)`, `map(release:arr[5:10])`, `map(arr[3:10])`.
- Important APIs/builtins: `omp_get_num_devices`, `__builtin_abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `f`, `g` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `omp.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `/* { dg-do run }  */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
