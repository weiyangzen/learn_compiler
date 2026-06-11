# Research: sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_set_neonq.c

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_set_neonq.c`
- Purpose: verifies `svset_neonq_*` replaces the first 128-bit NEON segment of an SVE vector with a supplied NEON vector.
- Important symbols/config: same bridge header, overload macro, type matrix, and C/C++ dual coverage as sibling bridge tests.
- Dependencies/integration: requires `+neon +sve +bf16`; checks lowering to a single `llvm.vector.insert.*` into segment `0`.
- Integration role: covers the “update SVE from NEON payload” bridge path used by ACLE wrappers.
- Risks: like the other bridge tests, fragile to intrinsic or canonicalization changes but intentionally so.
- Study notes: this file plus `get` and `dup` together define the bridge lowering vocabulary: `extract`, `insert`, and `insert+dupq.lane`.
