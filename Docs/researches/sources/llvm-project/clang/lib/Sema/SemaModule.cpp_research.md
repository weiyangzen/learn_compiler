# Research: sources/llvm-project/clang/lib/Sema/SemaModule.cpp

Source group: `group-004975-f595e0e5772e`
Grouped report: `Docs/researches/groups/group-004975-f595e0e5772e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaModule.cpp`
- Purpose: central semantic implementation for Clang modules and C++20 named modules, including module declarations/imports, header units, export blocks, module-scope ownership, and TU-local exposure checks.
- Important symbols: `checkModuleImportContext` enforces top-level / `extern "C"` import placement; `makeTransitiveImportsVisible` and `isImportingModuleUnitFromSameModule` implement named-module visibility propagation; `ActOnGlobalModuleFragmentDecl`, `HandleStartOfHeaderUnit`, `ActOnModuleDecl`, `ActOnPrivateModuleFragmentDecl`, and `ActOnModuleImport` form the main module state machine; `ActOnAnnotModuleBegin/End` and `BuildModuleInclude` cover Clang module include pragmas; `ActOnStartExportDecl` / `ActOnFinishExportDecl` validate export regions; `ExposureChecker` and `ReferenceTULocalChecker` diagnose standard-module exposure of TU-local entities.
- Dependencies/configuration: tightly coupled to `Preprocessor`, `HeaderSearch`/`ModuleMap`, `ASTContext`, `VisibleModuleSet`, `LangOptions`, `ImportDecl`/`ExportDecl`, and diagnostics; it also mutates translation-unit ownership (`Visible`, `ReachableWhenImported`, `ModulePrivate`) and tracks `ModuleScopes`.
- Integration role: this file owns the semantic transition from parser directives into module AST nodes, visibility state, initializer sequencing, and conformance diagnostics for named modules and Clang header/module-map flows.
- Risks/study notes: statefulness is the main complexity risk (`ModuleScopes`, `VisibleModules`, `ImportState`, `CurrentModule`, implicit imports); there are deliberate recovery hacks such as temporarily clearing `LangOpts.CurrentModule` during implicit interface import and relaxed exposure behavior for some existing header patterns; the exposure checker is specification-driven but still has TODOs and exceptions, so it is worth reading alongside the cited `[module.*]` and `[basic.link]` rules.
