# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_minp.c

Source group: `group-005149-86bfb01b6662`
Grouped report: `Docs/researches/groups/group-005149-86bfb01b6662_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_minp.c`
- Purpose: pairwise minimum coverage for signed/unsigned integers and floats, matching the structure of `maxp`.
- Important symbols/config: same standard SVE2 ACLE test harness, with `_m` and `_x` forms for all visible type families.
- Dependencies and lowering: uses `llvm.aarch64.sve.sminp.*`, `uminp.*`, and `fminp.*`; wider-than-8-bit cases narrow predicates before the intrinsic call.
- Integration role: ensures Clang selects the correct minimum intrinsic family and preserves type width/predicate handling across ACLE spellings.
- Risks/study notes: direct mirror of `maxp`; best read together to spot the signed/unsigned/float intrinsic naming patterns.
