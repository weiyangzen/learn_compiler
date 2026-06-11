# Research: sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_get_neonq.c

Source group: `group-005737-6d5b8d639701`
Grouped report: `Docs/researches/groups/group-005737-6d5b8d639701_research.md`

## `sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_get_neonq.c`
- Purpose: verifies `svget_neonq_*` extracts the first 128-bit NEON-sized segment from an SVE vector.
- Important symbols/config: same bridge header and `SVE_ACLE_FUNC` overload machinery as the dup test; covers the same scalar element families and C/C++ modes.
- Dependencies/integration: requires `+neon +sve +bf16`; checks direct lowering to `llvm.vector.extract.*(..., 0)`.
- Integration role: proves the “SVE to NEON” half of the bridge intrinsic family lowers without extra shuffles or lane manipulation.
- Risks: exact dependence on current LLVM vector-extract intrinsic naming and first-segment convention.
- Study notes: unlike `dup`, there is no intermediate SVE op; extraction is a pure `vector.extract` from scalable to fixed-width vector.
