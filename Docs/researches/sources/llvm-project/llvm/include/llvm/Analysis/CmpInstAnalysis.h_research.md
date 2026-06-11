# Research: sources/llvm-project/llvm/include/llvm/Analysis/CmpInstAnalysis.h

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CmpInstAnalysis.h`
- Purpose: utilities for reasoning about compare predicates and decomposing certain integer bit-test compares.
- Important symbols: `getICmpCode`/`getPredForICmpCode`, `predicatesFoldable`, `getFCmpCode`/`getPredForFCmpCode`, `DecomposedBitTest`, `decomposeBitTestICmp`, `decomposeBitTest`.
- Dependencies/integration: uses `CmpInst::Predicate`, `APInt`, `Type`, `Value`; typically consumed by InstCombine and other canonicalization/folding passes.
- Risks: predicate-code folding assumes sign compatibility except for equality cases; misuse can silently produce invalid predicate combinations. Bit-test decomposition is intentionally partial and gated by flags like `AllowNonZeroC` and `DecomposeAnd`.
- Study notes: the encoded predicate masks are the central trick; the file comment’s truth-table mapping is what enables boolean algebra on compares.
