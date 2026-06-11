# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mov.c

Source group: `group-005135-3075e18045ea`
Grouped report: `Docs/researches/groups/group-005135-3075e18045ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mov.c`
- Purpose: codegen test for boolean zeroing move `svmov_b_z`.
- Important symbols/configuration: same general SVE/SME harness as the larger test files, including `MODE_ATTR` and overloaded-form support; only the boolean `_b` zeroing variant is present in the visible snippet.
- Dependencies: `<arm_sve.h>`, `svbool_t`, and LLVM intrinsic `llvm.aarch64.sve.and.z.nxv16i1`.
- Integration role: checks that Clang lowers boolean masked move as a predicate zeroing logical-and with itself, rather than requiring a dedicated move intrinsic. It also confirms C++ mangling and compile acceptance for SVE/SME modes.
- Risks and study notes: the interesting detail is that “move” is implemented as `and.z` in IR, so backend or pattern-matching changes could accidentally alter this canonical lowering. Since only the boolean case is visible, do not generalize this implementation strategy to other element types without more source.
