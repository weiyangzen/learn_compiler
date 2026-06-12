# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/ptr-attach-2.c

**Purpose**
Checks pointer attachment and mapped-pointer identity rules during target data mapping.

**Important APIs/Data Structures**
- Entry points/helpers: `foo`, `main`.
- File-scope or top-level state: `struct blk { int x, y; };`.
- OpenMP constructs under test: `target enter data`, `target`, `target exit data`.
- Representative map clauses: `map(to:l[ :1])`, `map(to:l->m.blocks[i][ :l->m.num_blocks[i]])`, `map(from:l->m.blocks[i][ :l->m.num_blocks[i]])`, `map(from:l[ :1])`.
- Important APIs/builtins: `abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `foo` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `stdlib.h`.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
