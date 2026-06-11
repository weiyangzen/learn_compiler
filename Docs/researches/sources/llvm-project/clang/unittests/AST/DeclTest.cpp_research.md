# Research: sources/llvm-project/clang/unittests/AST/DeclTest.cpp

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/DeclTest.cpp`
- Purpose: focused `Decl`-level semantic tests for AST behavior, name mangling, linkage, modules/header units, template metadata, and source-range correctness.
- Important symbols: `AsmLabelAttr::Create`, `ItaniumMangleContext::mangleName`, `GlobalDecl` ctor/dtor variants, `getFormalLinkage()`, `isInExportDeclContext()`, `getNonTransparentDeclContext()`, `getTemplateArgsAsWritten()`.
- Dependencies/config: heavy use of `buildASTFromCodeWithArgs`, AST matchers, Apple/i386 target selection for label-prefix and mangling tests, and `-std=c++20` for module/header-unit coverage.
- Integration/risk/study notes: this file bridges AST declarations with ABI-sensitive behavior and module ownership rules, including implicitly declared allocation functions being attached to the explicit global module; some tests are target- and matcher-order-sensitive.
