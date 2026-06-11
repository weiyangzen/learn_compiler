# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperCompares.cpp

Source group: `group-006279-618b9a68a397`
Grouped report: `Docs/researches/groups/group-006279-618b9a68a397_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/CombinerHelperCompares.cpp`
- Purpose: canonicalizes integer and FP compares and constant-folds compares when both operands are constant.
- Important symbols: `constantFoldICmp`, `constantFoldFCmp`, `matchCanonicalizeICmp`, `matchCanonicalizeFCmp`.
- Dependencies/configuration: uses `GIConstant`/`GFConstant` helpers, `CmpInst`/`ICmpInst`/`FCmpInst` predicate utilities, destination-constant legality checks, and `getICmpTrueVal(getTargetLowering(), ...)` for target-correct boolean materialization.
- Integration role: keeps compare IR in canonical “constant on RHS” form and replaces constant/constant compares with target-appropriate boolean constants, simplifying later combines and selection.
- Risks/study notes: only scalar constants are folded here; vector constant compares are intentionally skipped; FP compare rebuild preserves original FP flags in the non-folding canonicalization path; boolean true value is target-dependent, so later code must not assume `1` unless target boolean content guarantees it.
