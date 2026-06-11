# Research: sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_dup_neonq.c

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_dup_neonq.c`
- Purpose: verifies ACLE NEON-to-SVE bridge intrinsic `svdup_neonq_*` lowers correctly for all supported element types.
- Important symbols/config: includes `<arm_neon_sve_bridge.h>`, supports both spelled and overloaded forms via `SVE_ACLE_FUNC`, and covers signed/unsigned integer, FP16/32/64, and BF16 types in both C and C++.
- Dependencies/integration: requires `+neon +sve +bf16`; checks lowering to `llvm.vector.insert.*` followed by `llvm.aarch64.sve.dupq.lane.*` with lane `0`. C++ checks confirm mangled entry points still lower identically.
- Integration role: frontend bridge intrinsic coverage between fixed-width NEON vectors and scalable SVE vectors.
- Risks: highly IR-shape-sensitive; any intrinsic renaming or different canonicalization would require mass check updates.
- Study notes: the pattern is consistent: insert the 128-bit NEON vector into the first segment of an SVE vector, then duplicate that quad across the scalable result.
