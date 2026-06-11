# Research: sources/llvm-project/clang/unittests/Sema/GslOwnerPointerInference.cpp

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/Sema/GslOwnerPointerInference.cpp`
- Purpose: verifies attribute propagation/inference for `[[gsl::Owner]]` across template forward declarations and definitions.
- Important symbols: AST matcher `classTemplateSpecializationDecl(hasName("C"), hasAttr(clang::attr::Owner))` and three scenarios: both declarations annotated, only forward declaration annotated, and late forward declaration annotated.
- Dependencies/integration: uses the ASTMatchers test harness to assert final specialization metadata seen by Sema/AST.
- Risks/study notes: narrowly scoped but important for declaration-merging behavior; it does not cover `Pointer` or mixed owner/pointer interactions.
