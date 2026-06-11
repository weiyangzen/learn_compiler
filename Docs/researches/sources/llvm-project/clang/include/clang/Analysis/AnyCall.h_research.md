# Research: sources/llvm-project/clang/include/clang/Analysis/AnyCall.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/AnyCall.h`
- Purpose: normalizes several callable forms into one abstraction for downstream analyses.
- Important symbols: `AnyCall::Kind` distinguishes functions, ObjC methods, blocks, destructors, constructors, inherited constructors, allocators, and deallocators; constructors accept both AST expressions and declarations; `forExpr`/`forDecl` return `std::optional<AnyCall>`; query methods expose parameters, return type, identifier, decl, expr, and kind.
- Dependencies/integration: depends on Clang AST call-expression families and declaration hierarchies; useful wherever analysis code wants “call-like” handling without duplicating AST switching.
- Risks/study notes: `Decl *D` may be null for indirect calls; block support is incomplete on the declaration side (`forDecl` has a FIXME); return-type lookup differs depending on whether a concrete expression is present.
