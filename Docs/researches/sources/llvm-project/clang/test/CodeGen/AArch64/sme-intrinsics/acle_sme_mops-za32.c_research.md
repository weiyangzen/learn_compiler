# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_mops-za32.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-intrinsics/acle_sme_mops-za32.c`
- Purpose: tests non-accumulating outer-product SME operations (`mops`) for ZA32.
- Important symbols/config: parallels the MOPA ZA32 matrix across S8/U8/BF16/F16/F32 and mixed-sign `sumops`/`usmops`; all functions require streaming ZA inout state.
- Dependencies/integration: checks lowering to `llvm.aarch64.sme.smops/umops/mops/sumops/usmops` intrinsic families, again with predicate narrowing by lane width.
- Risks/study notes: this is mostly a naming/selection regression suite; the useful comparison is against `mopa`, where the only semantic difference at this layer is the selected intrinsic family.
