# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-is-accessible-2.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- OpenMP constructs under test: `requires`.

**Control Flow**
- Some cases are expected to stop during compilation or link-time offload merging, so the important control path is diagnostic emission rather than runtime execution.

**Dependencies**
- Headers: `target-is-accessible-1.c`.

**Integration Points**
- The file plugs into the libgomp testsuite as a narrowly scoped regression check.

**Risks**
- Cross-translation-unit `requires` tests are sensitive to toolchain merge behavior and can fail with secondary linker/offload noise that hides the intended diagnostic.

**Test/Build Signals**
- Harness directives: `/* { dg-require-effective-target omp_usm } */`.
