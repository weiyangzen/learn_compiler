# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_rinti.c

Source group: `group-005140-992738e4b640`
Grouped report: `Docs/researches/groups/group-005140-992738e4b640_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_rinti.c`
Purpose: codegen coverage for predicated `svrinti` rounding intrinsics on f16/f32/f64.

- Important symbols/config: same shared macro scaffold as adjacent tests; every function is a one-line wrapper around the ACLE builtin to make IR diffs easy to localize.
- Dependencies/integration: checks `llvm.aarch64.sve.frinti.*` after `svbool_t` narrowing.
- Risks/study notes: near-clone structure means the important information is the exact intrinsic name (`frinti`) and preserved predication contract. These repetitive tests guard against tablegen/builtin mapping drift.
