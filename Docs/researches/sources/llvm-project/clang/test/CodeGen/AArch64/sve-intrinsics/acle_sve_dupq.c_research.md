# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_dupq.c

Source group: `group-005128-5129a7f6cb7c`
Grouped report: `Docs/researches/groups/group-005128-5129a7f6cb7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_dupq.c`
- Purpose: tests `svdupq_lane_*` and `svdupq_n_*`, which duplicate from a fixed-width tuple/quad-style source into scalable SVE vectors.
- Important symbols/config: same `MODE_ATTR` and `SVE_ACLE_FUNC` macro structure as other ACLE tests; `svdupq_n_*` signatures enumerate all source lanes explicitly, matching the fixed-size source tuple width for each element type.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.dupq.lane.*` and `llvm.vector.insert.*`; bool forms additionally use `ptrue`, `cmpne(.wide)`, and `convert.to.svbool.*`.
- Integration role: confirms Clang materializes fixed-length vectors with `insertelement`, inserts them into scalable vectors with `llvm.vector.insert`, then uses `dupq.lane`; bool forms verify the extra normalization path from C `bool` scalars to integer elements back into predicate masks.
- Risks: IR is verbose and structurally brittle, especially for `svdupq_n_b*` where frontend boolean normalization creates many instructions; `bf16` coverage again relies on expected implicit-declaration warnings, so header evolution can change test intent.
- Study notes: unlike `svdup_n_*`, `svdupq_n_*` is really “build fixed vector, then duplicate one lane from it”; the `lane` tests use dynamic `uint64_t index`, while the `_n_` tests always duplicate lane 0 from the packed fixed vector.
