# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/BugSuppression.cpp

Source group: `group-005001-55d3295de755`
Grouped report: `Docs/researches/groups/group-005001-55d3295de755_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/BugSuppression.cpp`
- Purpose: implements `BugSuppression::isSuppressed`, mapping bug report locations to `[[clang::suppress]]` ranges found in AST declarations/statements.
- Important symbols:
  - `hasSuppression(const Decl *)` / `hasSuppression(const AttributedStmt *)`: currently only honor plain non-GSL suppressions with no diagnostic identifiers.
  - `CacheInitializer : DynamicRecursiveASTVisitor`: walks a declaration once and records suppression `SourceRange`s into `CachedSuppressionLocations`.
  - `preferTemplateDefinitionForTemplateSpecializations(...)`: rewrites class/function template specializations back to primary/partial-specialization definitions so template-level suppressions apply to instantiated code.
  - `fullyContains(...)`: range containment that works across macro locations via `SourceManager::isBeforeInTranslationUnit`.
- Dependencies: `BugReport`, `PathDiagnosticLocation`, Clang AST attrs/statements/decls, LLVM time profiler.
- Integration role: sits on bug emission path; converts a `BugReport` location or uniqueing location into a containment query against cached suppression ranges on the relevant declaration chain.
- Risks:
  - checker-name / hashtag filtering is unimplemented despite API comments.
  - fallback to `TranslationUnitDecl` if `DeclWithIssue` is missing is explicitly called out as slow and undesirable.
  - range semantics around macros/attributed statements are carefully hand-rolled; future AST/source-location behavior changes could break suppression boundaries.
- Study notes: the template-specialization remapping is the subtle part; it exists to make lexical-parent walking find suppressions on inline template definitions rather than instantiated namespace contexts.
