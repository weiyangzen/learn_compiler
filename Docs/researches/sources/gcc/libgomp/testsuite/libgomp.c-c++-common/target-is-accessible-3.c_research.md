# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/target-is-accessible-3.c

**Purpose**
Offloading test that stresses OpenMP target mapping, presence, accessibility, ABI, or runtime helper behavior.

**Important APIs/Data Structures**
- The key structure is the minimal test harness state wrapped around one OpenMP construct.

**Control Flow**
- The file follows a compact testsuite pattern: initialize state, enter one focused OpenMP construct, then validate the observed result or diagnostic.

**Dependencies**
- Headers: `target-is-accessible-1.c`.

**Integration Points**
- The file plugs into the libgomp testsuite as a narrowly scoped regression check.

**Risks**
- The main risk is silent compiler/runtime behavior drift in a narrowly targeted regression scenario.

**Test/Build Signals**
- Harness directives: `/* { dg-require-effective-target offload_target_amdgcn_with_xnack } */`; `/* { dg-additional-options "-foffload-options=amdgcn-amdhsa=-mxnack=on" } */`.
