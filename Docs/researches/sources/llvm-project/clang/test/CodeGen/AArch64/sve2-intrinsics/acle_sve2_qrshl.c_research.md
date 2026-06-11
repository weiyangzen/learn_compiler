# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshl.c

Source group: `group-005152-5d4ee5424230`
Grouped report: `Docs/researches/groups/group-005152-5d4ee5424230_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qrshl.c`
Purpose: exhaustive CodeGen coverage for SVE2 `svqrshl` ACLE builtins, including signed/unsigned element types, predication modes (`_z`, `_m`, `_x`), and scalar-immediate `_n_` forms. The file validates Clang’s lowering to `llvm.aarch64.sve.{sqrshl,uqrshl}` and `.u` variants, plus the mask-handling IR around them.

Important symbols/configuration: `SVE_ACLE_FUNC` switches between explicit and overloaded ACLE spellings via `SVE_OVERLOADED_FORMS`; `CPP-CHECK` asserts C++ mangled entry points; `-fclang-abi-compat=latest`, `+sve`, and `+sve2` are required in all `RUN` lines. `_z` tests show `select`-based zeroing of inactive lanes, `_m` passes the original vector through, and `_n_*` tests show scalar shift counts being splatted with `insertelement`/`shufflevector`.

Dependencies/integration role: depends on `<arm_sve.h>`, Clang’s AArch64 SVE2 builtin definitions, LLVM AArch64 SVE intrinsics, and `FileCheck`. This is a front-end ABI/lowering regression test, not a behavioral execution test.

Risks/study notes: most coverage is pattern repetition, so update drift is likely when intrinsic naming or predication lowering changes. The visible `convert.from.svbool.nxvXi1` steps for 16/32/64-bit lanes are important: they encode the lane-width-specific predicate conversion that must remain stable. The `_x` forms are worth watching because they lower to distinct `.u` intrinsic names rather than the zeroing path used by `_z`.
