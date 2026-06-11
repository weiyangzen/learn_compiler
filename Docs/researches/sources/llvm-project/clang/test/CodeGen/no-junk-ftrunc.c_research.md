# Research: sources/llvm-project/clang/test/CodeGen/no-junk-ftrunc.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-junk-ftrunc.c`
Purpose: ensures non-strict float-cast-overflow mode uses saturating conversion intrinsics instead of the old workaround attribute, and strict mode keeps plain `fptosi/fptoui`.  
Important symbols/configuration: `-fno-strict-float-cast-overflow`, `llvm.fptosi.sat`, `llvm.fptoui.sat`, absence of `"strict-float-cast-overflow"` attribute.  
Dependencies/integration: exercises frontend lowering choice for FP-to-int casts and attribute emission policy.  
Risks/study notes: protects optimizer-facing IR shape; particularly important because the previous workaround was attribute-based.
