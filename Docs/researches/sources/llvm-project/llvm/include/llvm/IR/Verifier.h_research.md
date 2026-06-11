# Research: sources/llvm-project/llvm/include/llvm/IR/Verifier.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Verifier.h`
- Purpose: declares module/function verification APIs and the TBAA-specific verifier helper.
- Important symbols: `TBAAVerifier` with caches `TBAABaseNodes` and `TBAAScalarNodes`, plus helpers for base-node and scalar-node validation; top-level APIs `verifyFunction`, `verifyModule`, `createVerifierPass`; new-PM types `VerifierAnalysis` and `VerifierPass`.
- Dependencies/integration: uses `PassManager` for analysis/pass wrappers; verification can distinguish IR breakage from debug-info breakage; TBAA verification traverses metadata attached to instructions.
- Risks/study notes: this header exposes interfaces only, so exact verifier coverage lives elsewhere; callers can choose fatal vs non-fatal pass behavior; `BrokenDebugInfo` allows debug-info failures to be reported without treating the whole module as invalid.
