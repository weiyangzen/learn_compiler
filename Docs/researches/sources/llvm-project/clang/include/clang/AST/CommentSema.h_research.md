# Research: sources/llvm-project/clang/include/clang/AST/CommentSema.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/CommentSema.h`
- Purpose: semantic analysis and AST-construction API for documentation comments.
- Important symbols: `Sema::actOn*` builders for all node kinds, `setDecl`, `copyArray`, semantic state like `ThisDeclInfo`, `TemplateParameterDocs`, `BriefCommand`, `HeaderfileCommand`, and `HTMLOpenTags`, plus private validation/resolution helpers.
- Dependencies: `Comment.h`, diagnostics, source locations, LLVM string containers, declaration/preprocessor forward declarations, and mutable `CommandTraits`.
- Integration role: binds parsed comments to declaration context, resolves `\param` / `\tparam` references, determines inline render kinds, validates duplicate/empty/returns/container commands, and finalizes `FullComment`.
- Risks: behavior is highly stateful and declaration-sensitive; semantic checks depend on successfully inspecting the attached declaration; HTML balancing and parameter resolution can emit diagnostics based on partial parse state.
- Study notes: this is where lazy `DeclInfo` population and semantic name resolution meet; `getInlineCommandRenderKind` is the policy hook for display semantics.
