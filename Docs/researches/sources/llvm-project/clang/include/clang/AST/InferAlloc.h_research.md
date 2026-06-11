# Research: sources/llvm-project/clang/include/clang/AST/InferAlloc.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/InferAlloc.h`
- Purpose: declares allocation-type inference helpers for allocation call expressions.
- Important symbols: `inferPossibleType(const CallExpr*, const ASTContext&, const CastExpr*)` infers an allocated type from a call, and `getAllocTokenMetadata(QualType, const ASTContext&)` extracts the metadata needed to build an LLVM allocation-token ID.
- Dependencies/configuration: lightweight interface over `ASTContext`, `Expr`, and `llvm::AllocTokenMetadata`.
- Integration role: provides AST-level support for allocation analysis and downstream allocation-token generation without forcing callers to understand inference details.
- Risks: the interface is intentionally narrow and returns `QualType` / `optional` only; ambiguity and failure are part of the contract. Since no implementation is shown, callers should not assume broad coverage beyond supported allocation-call patterns.
- Study notes: this header is an integration seam to LLVM allocation-token infrastructure; follow users of `AllocTokenMetadata` to see what precision is required from the inference.
