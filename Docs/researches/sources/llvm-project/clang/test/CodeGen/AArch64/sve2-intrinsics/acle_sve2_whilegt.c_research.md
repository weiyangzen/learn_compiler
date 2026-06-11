# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilegt.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_whilegt.c`
- Purpose/config: Companion to `whilege`, checking `svwhilegt_*` scalar-comparison predicate generation for signed and unsigned 32/64-bit counters.
- Important symbols/deps: Signed cases use `llvm.aarch64.sve.whilegt.*`; unsigned cases use `whilehi.*`. As in `whilege`, `b16/b32/b64` variants require conversion back to canonical `svbool_t`.
- Integration/risk/study notes: The main study point is the signed/unsigned split between `whilegt` and `whilehi`. Coverage stays at direct CodeGen level and does not validate boundary values or front-end diagnostics.
