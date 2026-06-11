# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-subscript-ops.c

Source group: `group-005146-4ecf596bdee1`
Grouped report: `Docs/researches/groups/group-005146-4ecf596bdee1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vls-subscript-ops.c`
- Purpose: CodeGen test for fixed-length SVE vector subscripting with `arm_sve_vector_bits(512)` types. It verifies that `a[b]` on fixed SVE typedefs lowers through `llvm.vector.extract.*` from scalable SVE IR into fixed-width vectors, then `extractelement`.
- Important symbols/config: `N 512`; `fixed_*_t` typedefs over `svint*`, `svuint*`, `svfloat*`, `svbool_t`; run line fixes `vscale` to 4 and pipes IR through `opt -passes=sroa` before `FileCheck`.
- Dependencies/integration/risks/study notes: Depends on `<arm_sve.h>`, AArch64 SVE target registration, and stable LLVM intrinsic names. Coverage is only reads for integer/float element types shown; `fixed_bool_t` is defined but unused. Good study point for how Clang bridges scalable ABI values into fixed-length vector semantics.
