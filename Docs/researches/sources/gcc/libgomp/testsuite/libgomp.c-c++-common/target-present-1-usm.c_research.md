# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-present-1-usm.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- OpenMP constructs under test: `requires`.

**Control Flow**
- Some cases are expected to stop during compilation or link-time offload merging, so the important control path is diagnostic emission rather than runtime execution.

**Dependencies**
- Headers: `target-present-1.c`.

**Integration Points**
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.

**Risks**
- Cross-translation-unit `requires` tests are sensitive to toolchain merge behavior and can fail with secondary linker/offload noise that hides the intended diagnostic.
- `present`-clause tests intentionally trigger runtime errors in some paths, so harness output matching must stay aligned with libgomp diagnostics.

**Test/Build Signals**
- Harness directives: `/* { dg-require-effective-target omp_usm } */`; `/* No 'dg-shouldfail'.  */`.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
