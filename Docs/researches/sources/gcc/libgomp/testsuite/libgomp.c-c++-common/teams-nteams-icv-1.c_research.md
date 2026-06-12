# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/teams-nteams-icv-1.c

**Purpose**
Checks team/thread-count control semantics and the runtime interpretation of OpenMP execution-control clauses.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- OpenMP constructs under test: `teams`, `target`, `target teams`.
- Representative map clauses: `map(from: nteams)`, `map(from: num_teams)`.
- Important APIs/builtins: `omp_get_max_teams`, `omp_get_team_num`, `omp_get_num_teams`, `omp_get_num_devices`, `omp_set_num_teams`, `__builtin_abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `omp.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `and with remote execution, dg-set-target-env-var does not work with`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
