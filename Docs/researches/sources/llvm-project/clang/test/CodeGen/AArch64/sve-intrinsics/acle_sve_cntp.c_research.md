# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntp.c

Source group: `group-005126-1aaea425d8f6`
Grouped report: `Docs/researches/groups/group-005126-1aaea425d8f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cntp.c`
- Purpose: verifies predicate population-count intrinsics `svcntp_b8/b16/b32/b64`, which count active elements in `op` under controlling predicate `pg`.
- Important symbols/config: `MODE_ATTR` supports SME streaming; `b8` uses raw `svbool_t`, while `b16/b32/b64` first narrow both `pg` and `op` with `convert.from.svbool` before calling `llvm.aarch64.sve.cntp.*`.
- Integration, dependencies, risks, study notes: this file is about predicate representation, not data vectors; the primary risk is using the wrong predicate width for the lane granularity, since both arguments are masks and both must be converted consistently.
