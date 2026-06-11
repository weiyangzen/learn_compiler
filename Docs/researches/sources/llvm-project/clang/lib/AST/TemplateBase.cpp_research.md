# Research: sources/llvm-project/clang/lib/AST/TemplateBase.cpp

Source group: `group-004839-5db051f49b78`
Grouped report: `Docs/researches/groups/group-004839-5db051f49b78_research.md`

## `sources/llvm-project/clang/lib/AST/TemplateBase.cpp`
- Purpose: implements core `TemplateArgument` storage, dependence, profiling, structural equality, printing, and source-location wrappers such as `TemplateArgumentLoc` and `ASTTemplateArgumentListInfo`.
- Important symbols: helpers `printIntegral`, `getArrayDepth`, and `needsAmpersandOnTemplateArg`; `TemplateArgument::initFromType/initFromDeclaration/initFromIntegral/initFromStructural`; constructors from `APSInt` and `APValue`; `getAsSimpleValueDeclRef` choosing compact declaration-based representations; `getDependence`, `isDependent`, `isPackExpansion`, `getNonTypeTemplateArgumentType`, `Profile`, `structurallyEquals`, `getPackExpansionPattern`, and `print`. Location/storage support lives in `TemplateArgumentLoc`, `TemplateArgumentLocInfo`, `ASTTemplateArgumentListInfo`, and `ASTTemplateKWAndArgsInfo`.
- Dependencies/configuration: uses `ASTContext` arena allocation, `APValue`, `APSInt`, `Expr`, `Type`, `TemplateName`, `PrettyPrinter`, diagnostics, and `llvm::FoldingSetNodeID`. Printing behavior depends on `PrintingPolicy` flags such as `UseEnumerators` and `MSVCFormatting`.
- Integration role: this is the shared representation layer for template arguments across parsing, semantic analysis, AST storage, diagnostics, hashing, and pretty-printing.
- Risks: representation is subtle and space-sensitive. Non-type arguments can be stored as declaration, integral, null pointer, expression, or structural value depending on form; mistakes here affect canonicalization and equality. Profiling of expression arguments falls back to pointer identity unless marked canonical. Several FIXMEs note incomplete decomposition of structural values and declaration-form objects.
- Study notes: the most useful mental model is the split between semantic kind and storage form. For non-type arguments, watch when Clang prefers `Declaration` over `StructuralValue`, and how `TemplateArgumentLoc::getSourceRange()` reconstructs ranges differently for trivial vs non-trivial loc info.
