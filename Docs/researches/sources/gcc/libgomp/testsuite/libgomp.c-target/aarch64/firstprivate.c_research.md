# Research: sources/gcc/libgomp/testsuite/libgomp.c-target/aarch64/firstprivate.c

**Purpose**
AArch64 SVE-specific runtime test for `firstprivate` handling of scalable vector values across several OpenMP region kinds.

**Important APIs/Data Structures**
- Entry points/helpers: `vec_compare`, `firstprivate_sections`, `firstprivate_for`, `firstprivate_distribute`, `main`.
- OpenMP constructs under test: `parallel for`, `parallel sections`, `section`, `teams`, `distribute`.
- Important APIs/builtins: `__builtin_abort`, `sve`, `svint32_t`, `svbool_t`, `svnot_b_z`, `svptrue_b32`, `svcmpeq_s32`, `svptest_any`, `svld1_s32`, `svindex_s32`, `svadd_s32_z`, `svst1_s32`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- Helper routines such as `vec_compare`, `firstprivate_sections`, `firstprivate_for`, `firstprivate_distribute` set up reusable OpenMP regions or checks.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Headers: `arm_sve.h`, `omp.h`.
- Depends on the OpenMP runtime interface exposed by `omp.h` and the compiler lowering for the used directives.
- Architecture dependency: requires AArch64 SVE ACLE types and operations from `arm_sve.h`.

**Integration Points**
- Integrated with the DejaGnu testsuite as a runtime test case.

**Risks**
- The test is hardware- and ABI-sensitive because scalable-vector `firstprivate` copies must preserve lane values across region entry.

**Test/Build Signals**
- Harness directives: `/* { dg-do run { target aarch64_sve256_hw } } */`; `/* { dg-options "-msve-vector-bits=256 -fopenmp -O2" } */`.
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
