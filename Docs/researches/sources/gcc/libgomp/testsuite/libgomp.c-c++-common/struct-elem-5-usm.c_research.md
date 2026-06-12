# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/struct-elem-5-usm.c

**Purpose**
Verifies mapping and access of structure elements in offloaded regions, including unified/shared-memory variants where applicable.

**Important APIs/Data Structures**
- OpenMP constructs under test: `requires`.

**Control Flow**
- Some cases are expected to stop during compilation or link-time offload merging, so the important control path is diagnostic emission rather than runtime execution.

**Dependencies**
- Headers: `struct-elem-5.c`.

**Integration Points**
- Expected diagnostics or runtime stderr output are part of the pass/fail contract, so the file integrates with the harness through output matching.

**Risks**
- Cross-translation-unit `requires` tests are sensitive to toolchain merge behavior and can fail with secondary linker/offload noise that hides the intended diagnostic.

**Test/Build Signals**
- Harness directives: `/* { dg-require-effective-target omp_usm } */`; `/* No 'dg-shouldfail'.  */`.
- Pass/fail also depends on matching expected compiler, linker, or runtime messages.
