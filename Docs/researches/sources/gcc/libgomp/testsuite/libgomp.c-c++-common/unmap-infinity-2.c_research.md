# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/unmap-infinity-2.c

**Purpose**
Tests unusual map lifetime/unmapping behavior at the edge of the runtime bookkeeping rules.

**Important APIs/Data Structures**
- Entry points/helpers: `bar`, `main`.
- File-scope or top-level state: `int foo[16];`.
- OpenMP constructs under test: `declare target`, `target parallel`, `target exit data`.
- Representative map clauses: `map(delete: foo_copy[0:16])`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `bar` set up reusable OpenMP regions or checks.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.

**Dependencies**
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
