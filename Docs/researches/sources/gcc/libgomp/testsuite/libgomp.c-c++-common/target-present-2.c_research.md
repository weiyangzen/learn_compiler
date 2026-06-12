# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-present-2.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- OpenMP constructs under test: `target enter data`, `target`, `target exit data`.
- Representative map clauses: `map(alloc: a, c)`, `map(present)`, `map(from: c)`.
- Important APIs/builtins: `fprintf`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Execution crosses a host-to-device boundary through one or more `target`-family directives, then returns to host-side validation.

**Dependencies**
- Headers: `stdio.h`.
- Offload-capable toolchain behavior is part of the dependency surface even when the test is guarded by target selectors.

**Integration Points**
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.
- Exercises the compiler-to-libgomp handoff for outlined target regions and mapped-data descriptors.

**Risks**
- Behavior can vary with host-fallback versus real offload execution, so target selectors and runtime configuration affect whether the interesting path is exercised.
- `present`-clause tests intentionally trigger runtime errors in some paths, so harness output matching must stay aligned with libgomp diagnostics.

**Test/Build Signals**
- Harness directives: `/* { dg-output "CheCKpOInT(\n|\r\n|\r).*" } */`; `/* { dg-output "libgomp: present clause: not present on the device \\(addr: 0x\[0-9a-f\]+, size: \[0-9\]+ \\(0x\[0-9a-f\]+\\), dev: \[0-9\]+\\\)" { target offload_device_nonshared_as } } */`; `/* { dg-shouldfail "present error triggered" { offload_device_nonshared_as } } */`.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
- Build signal depends on successful lowering of OpenMP offload regions into host/device code plus the selected target availability conditions.
