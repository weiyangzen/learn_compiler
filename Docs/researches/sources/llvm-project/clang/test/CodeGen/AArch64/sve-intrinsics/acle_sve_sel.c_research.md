# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sel.c

Source group: `group-005140-992738e4b640`
Grouped report: `Docs/researches/groups/group-005140-992738e4b640_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_sel.c`
Purpose: verifies `svsel` lowering to LLVM `select` for integers, floats, predicates, and bf16.

- Important symbols/config: element widths above 8-bit require `svbool_t` narrowing via `llvm.aarch64.sve.convert.from.svbool.*`; `s8/u8/b` use the full `nxv16i1` predicate directly. The `svsel_bf16` case intentionally expects a warning for implicit declaration.
- Dependencies/integration: primary IR contract is `select`; no target intrinsic is required. The bf16 case is a negative/compatibility test embedded in the same file.
- Risks/study notes: the bf16 warning is the standout edge case and suggests a gap or historical limitation in ACLE surface support. This file is a good reference for when Clang should emit pure IR `select` instead of an SVE-specific intrinsic.
