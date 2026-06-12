# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/struct-elem-5.c

**Purpose**
Verifies mapping and access of structure elements in offloaded regions, including unified/shared-memory variants where applicable.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- OpenMP constructs under test: `target data`, `target enter data`.
- Representative map clauses: `map(alloc: s.a, s.c)`, `map(alloc: s.b)`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.

**Dependencies**
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.

**Test/Build Signals**
- Harness directives: `/* { dg-do run { target offload_device_nonshared_as } } */`; `/* { dg-output "Trying to map into device \\\[\[0-9a-fA-FxX\]+..\[0-9a-fA-FxX\]+\\\) structure element when other mapped elements from the same structure weren't mapped together with it" } */`; `/* { dg-shouldfail "" } */`.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
