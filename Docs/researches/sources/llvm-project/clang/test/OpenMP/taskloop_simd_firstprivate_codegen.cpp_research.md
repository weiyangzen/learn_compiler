# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_firstprivate_codegen.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_firstprivate_codegen.cpp`
- Purpose/config: IR regression for `taskloop simd firstprivate(...)`, with normal, PCH, lambda, blocks, and VLA-array variants; simd-only again asserts no runtime calls.
- Important symbols/dependencies: template `S<T>` with copy constructor, globals `g`/`sivar`, and extensive `FileCheck` assertions for capture structs, copying original values into private storage, class-array copy construction, scalar/array memcpy, duplicate callbacks, and destructor helpers.
- Integration/risk/study notes: complements `private_codegen` by verifying copy-in semantics instead of default-init semantics; key study area is how Clang stores original captured addresses in task shareds so duplicate tasks can reconstruct firstprivate state correctly.
