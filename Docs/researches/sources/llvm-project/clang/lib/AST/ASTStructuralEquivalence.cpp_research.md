# Research: sources/llvm-project/clang/lib/AST/ASTStructuralEquivalence.cpp

Source group: `group-004821-7bc49452a466`
Grouped report: `Docs/researches/groups/group-004821-7bc49452a466_research.md`

## `sources/llvm-project/clang/lib/AST/ASTStructuralEquivalence.cpp`
- Purpose: implements structural equivalence for Clang AST nodes, especially for AST import and ODR checking, using a queued graph walk over declaration pairs rather than recursive re-entry into public APIs.
- Important symbols: overloaded `IsStructurallyEquivalent(...)` helpers for `QualType`, `Decl`, `Stmt`, template constructs, records/enums/templates/ObjC nodes; `StmtComparer`; attribute comparison via `areDeclAttrsEquivalent`; and `StructuralEquivalenceContext::{IsEquivalent, checkDeclQueue, Finish}`.
- Dependencies/configuration: heavily depends on AST node classes, diagnostics, `LangOpts` (`C23`, `StrictTypeSpelling`, `IgnoreTemplateParmDepth`), and `StructuralEquivalenceKind::Minimal`; diagnostics are routed through `Diag1/Diag2` and downgraded via `getApplicableDiagnostic`.
- Integration role: central equivalence engine used by importer-style cross-AST matching, record/enum ODR checks, template parameter matching, and attribute-aware compatibility checks; it canonicalizes types unless strict spelling is requested and queues decl comparisons to avoid infinite revisits.
- Risks/study notes: comments at top are operationally important, because static helpers must not call the public `IsEquivalent` members or they corrupt `DeclsToCheck`/`VisitedDecls`; behavior changes materially in C23 mode (enum underlying types, record context rules, enum order, attribute checking); visible suspicious logic includes `TemplateName::AssumedTemplate` initializing both `TN1` and `TN2` from `N1`, and `Type::PackIndexing` where missing braces make pattern mismatch only fail if the index expression also mismatches.
