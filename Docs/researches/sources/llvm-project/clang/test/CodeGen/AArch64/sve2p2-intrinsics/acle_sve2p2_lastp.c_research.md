# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2p2_lastp.c

Source group: `group-005161-a656727fd17f`
Grouped report: `Docs/researches/groups/group-005161-a656727fd17f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p2-intrinsics/acle_sve2p2_lastp.c`
- Purpose: Mirrors `firstp`, but for `svlastp_b8/b16/b32/b64`.
- Important symbols/config: Same SME/SVE header split and `STREAMING` handling; functions directly call the ACLE APIs without macro indirection.
- Dependencies: Identical testing pipeline to `firstp`: SVE2.2/SME2.2 feature runs, `opt`, FileCheck, and C++ name coverage.
- Integration role: Confirms lowering to `llvm.aarch64.sve.lastp.*`, with predicate narrowing for `b16/b32/b64`.
- Risks: Structural-only regression coverage; any ABI or semantic issues in consumers of the returned `int64_t` remain outside scope.
- Study notes: Reading `firstp` and `lastp` together isolates the only meaningful backend difference: callee selection between `firstp` and `lastp`.
