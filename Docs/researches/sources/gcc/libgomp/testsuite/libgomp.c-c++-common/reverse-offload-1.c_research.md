# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/reverse-offload-1.c

**Purpose**
Exercises reverse offload control flow between host and device code paths.

**Important APIs/Data Structures**
- Entry points/helpers: `check_offload`, `tg_fn`, `my_func`, `main`.
- File-scope or top-level state: `static int global_var = 5;`.
- OpenMP constructs under test: `requires`, `declare target`, `target`, `end`.
- Representative map clauses: `map(tofrom: x2)`, `map(tofrom:x)`.
- Important APIs/builtins: `__builtin_abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `check_offload`, `tg_fn`, `my_func` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Some cases are expected to stop during compilation or link-time offload merging, so the important control path is diagnostic emission rather than runtime execution.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Testsuite multi-file dependency: `reverse-offload-1-aux.c`.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- This file is intentionally paired with an auxiliary translation unit, so correctness depends on cross-file offload metadata merging.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.
- Cross-translation-unit `requires` tests are sensitive to toolchain merge behavior and can fail with secondary linker/offload noise that hides the intended diagnostic.

**Test/Build Signals**
- Harness directives: `/* { dg-do run }  */`; `/* { dg-additional-options "-foffload-options=nvptx-none=-misa=sm_35" { target { offload_target_nvptx } } } */`; `/* { dg-additional-sources reverse-offload-1-aux.c } */`; `// { dg-additional-options "-Wno-deprecated-openmp" }`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
