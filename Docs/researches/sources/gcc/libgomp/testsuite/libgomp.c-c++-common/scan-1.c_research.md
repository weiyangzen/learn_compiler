# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/scan-1.c

**Purpose**
Exercises OpenMP scan semantics and the compiler/runtime contract around prefix computations.

**Important APIs/Data Structures**
- Entry points/helpers: `main`.
- File-scope or top-level state: `int a[N][M], b[N][M], c[N][M];`.
- OpenMP constructs under test: `parallel for simd`, `scan`.
- Important APIs/builtins: `__builtin_abort`.

**Control Flow**
- `main` is the entry point and orchestrates the test scenario.
- The main loop body is intended to be vectorized, with post-loop checks confirming clause semantics such as `linear`, `lastprivate`, or reductions.
- Failure is signaled immediately through `__builtin_abort`, `abort`, or `assert` once an observed value diverges from the expected OpenMP behavior.

**Dependencies**
- Primary dependency is GCC/libgomp OpenMP support for the directives used in this file.

**Integration Points**
- The file plugs into the libgomp testsuite as a narrowly scoped regression check.

**Risks**
- SIMD clause tests can become brittle when vectorization strategy or backend lane handling changes without affecting scalar correctness.

**Test/Build Signals**
- Runtime validation is embedded in the source through abort/assert checks instead of an external oracle.
