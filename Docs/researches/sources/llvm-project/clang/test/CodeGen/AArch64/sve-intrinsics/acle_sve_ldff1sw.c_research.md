# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1sw.c

Source group: `group-005132-a22e4a921f84`
Grouped report: `Docs/researches/groups/group-005132-a22e4a921f84_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_ldff1sw.c`
- Purpose: CodeGen coverage for SVE ACLE `svldff1sw*` first-faulting signed-word loads and their gather/indexed forms, checking lowering from `<arm_sve.h>` builtins to AArch64 LLVM intrinsics.
- Important symbols/config: `SVE_ACLE_FUNC` switches between full-name and overloaded ACLE spellings via `SVE_OVERLOADED_FORMS`; `RUN` lines exercise C/C++, overloaded/non-overloaded APIs, `+sve`, and FileCheck after `mem2reg,tailcallelim`.
- Dependencies/integration: depends on `arm_sve.h`, Clang ACLE builtin mapping, and intrinsics such as `llvm.aarch64.sve.ldff1.*`, `ldff1.gather.*`, and `convert.from.svbool`. `vnum` forms become `getelementptr`; scalar index-on-base-vector forms scale by element size with `shl ... , 2`.
- Semantics covered: scalar loads and gather loads from `int32_t` are sign-extended to 64-bit results for both `svint64_t` and `svuint64_t`; offset/index variants cover plain 64-bit offsets plus base-vector gathers using `svuint64_t`.
- Risks/study notes: tests validate IR shape, not runtime first-fault behavior or fault register state; note that even “u64” result forms still use `sext`, so the signedness difference is API-level typing, not different load semantics.
