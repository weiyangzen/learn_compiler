# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_revh.c

Source group: `group-005140-992738e4b640`
Grouped report: `Docs/researches/groups/group-005140-992738e4b640_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_revh.c`
Purpose: tests predicated halfword-reversal-within-elements (`svrevh`) for 32-bit and 64-bit signed/unsigned vectors.

- Important symbols/config: same `_z/_m/_x` contract as other predicated SVE ACLE tests; only widths where halfword reversal is meaningful are covered.
- Dependencies/integration: `svbool_t` is narrowed with `llvm.aarch64.sve.convert.from.svbool.*`, then lowered to `llvm.aarch64.sve.revh.*`.
- Risks/study notes: useful for seeing how Clang prunes unsupported element sizes rather than fabricating tests for all types. Compare with `revb`/`revw` to understand the hierarchy of within-element byte/halfword/word reversal intrinsics.
