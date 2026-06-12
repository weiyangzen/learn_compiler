# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/reverse-offload-2.c

**Purpose**
Exercises reverse offload control flow between host and device code paths.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- OpenMP constructs under test: `requires`, `target data`, `target`.
- Representative map clauses: `map(to: A)`.
- Important APIs/builtins: `__builtin_abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Some cases are expected to stop during compilation or link-time offload merging, so the important control path is diagnostic emission rather than runtime execution.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.
- Cross-translation-unit `requires` tests are sensitive to toolchain merge behavior and can fail with secondary linker/offload noise that hides the intended diagnostic.

**Test/Build Signals**
- Harness directives: `/* { dg-do run }  */`; `/* { dg-additional-options "-foffload-options=nvptx-none=-misa=sm_35" { target { offload_target_nvptx } } } */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
