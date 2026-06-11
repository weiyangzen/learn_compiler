# Research: sources/llvm-project/clang/test/OpenMP/task_private_codegen.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_private_codegen.cpp`
- Purpose: IR regression for `task private(...)`, contrasting private default construction against firstprivate copying for scalars, arrays, class types, lambdas, blocks, and array parameters.
- Important configuration: normal OpenMP, PCH, `LAMBDA`/`BLOCKS`/`ARRAY` modes, and `-fopenmp-simd` negative-runtime assertions.
- Symbols/dependencies: template `S<T>` with default ctor/dtor, `volatile double g`, static `sivar`, task private map helpers, destructor callbacks, and runtime task allocation APIs.
- Integration role: ensures private variables are materialized as fresh task-local storage with default initialization and proper destruction, not captured original values.
- Risks/study notes: compare directly with `task_firstprivate_codegen.cpp`; the distinguishing behavior is absence of source-value copying and presence of default construction.
