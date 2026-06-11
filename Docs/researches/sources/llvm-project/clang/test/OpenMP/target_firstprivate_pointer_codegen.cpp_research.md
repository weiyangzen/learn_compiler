# Research: sources/llvm-project/clang/test/OpenMP/target_firstprivate_pointer_codegen.cpp

Source group: `group-005924-bf8082418c5f`
Grouped report: `Docs/researches/groups/group-005924-bf8082418c5f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_firstprivate_pointer_codegen.cpp`
- Purpose: codegen regression for pointer-valued `firstprivate` on `target`, specifically that map types include `OMP_MAP_LITERAL` so runtimes pass raw pointer values instead of doing present-table lookup.
- Important symbols/configuration: seven small functions isolate explicit `firstprivate(ptr)`, `defaultmap(firstprivate:pointer)`, scalar defaultmap interactions, multiple pointers, `const` pointers, and pointer-to-pointer. FileCheck asserts maptype constants `288`, `800`, and documents the rejected old behavior `544`.
- Dependencies: Clang OpenMP offload codegen to `powerpc64le-ibm-linux-gnu`, LLVM IR emission, PCH replay, and `FileCheck`.
- Integration role: validates the contract between Clang’s map-type lowering and the OpenMP runtime ABI for pointer parameters.
- Risks/study notes: comments are part of the test’s intent and explain that `800` here means `TARGET_PARAM | LITERAL | IS_PTR`; `test3_defaultmap_scalar_double` comment claims map type `800` for `double`, so worth reading as a regression target rather than a generic rule summary.
