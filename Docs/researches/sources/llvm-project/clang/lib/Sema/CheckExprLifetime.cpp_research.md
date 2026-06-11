# Research: sources/llvm-project/clang/lib/Sema/CheckExprLifetime.cpp

Source group: `group-004960-3304d3d994b2`
Grouped report: `Docs/researches/groups/group-004960-3304d3d994b2_research.md`

## `sources/llvm-project/clang/lib/Sema/CheckExprLifetime.cpp`
- Purpose: statement-local lifetime analysis for temporaries, locals, pointer-like types, and lifetime annotations during initialization, assignment, capture, return, and musttail handling.
- Important symbols:
  - Lifetime classification: `LifetimeKind` plus `getEntityLifetime()` maps `InitializedEntity::Kind` to rules like `LK_Extended`, `LK_Return`, `LK_MemInitializer`, `LK_Assignment`, `LK_LifetimeCapture`.
  - Traversal machinery: `IndirectLocalPathEntry`, `IndirectLocalPath`, `visitLocalsRetainedByReferenceBinding`, `visitLocalsRetainedByInitializer`, `RevertToOldSizeRAII`.
  - GSL / lifetimebound logic: `isContainerOfPointer`, `isContainerOfOwner`, `isStdInitializerListOfPointer`, `shouldTrackFirstArgumentForConstructor`, `visitFunctionCallArguments`.
  - Diagnostics core: `checkExprLifetimeImpl(...)` with `TemporaryVisitor`, plus public wrappers `checkInitLifetime`, `checkAssignmentLifetime`, `checkCaptureByLifetime`, `checkExprLifetimeMustTailArg`.
- Dependencies and configuration:
  - Depends on AST expression forms, `InitializedEntity` / Sema initialization machinery, diagnostics, and lifetime annotation helpers from `clang/Analysis/Analyses/LifetimeSafety/LifetimeAnnotations.h`.
  - Diagnostics are feature-gated by warning enables, especially GSL-pointer and dangling-pointer assignment warnings.
  - Uses language-version checks for evolving standard behavior, for example C++23 and C++26 cases.
- Integration role:
  - This is a semantic checker used during initialization / assignment reasoning, not a whole-function CFG analysis.
  - It both emits diagnostics and mutates AST state in one place: lifetime extension is implemented by setting the extending decl on `MaterializeTemporaryExpr`.
  - It bridges core C++ temporary lifetime rules with Clang-specific annotation systems such as `[[clang::lifetimebound]]`, `lifetime_capture_by`, GSL pointer/owner annotations, and coroutine lifetimebound special cases.
- Risks / tricky behavior:
  - Path-sensitive reasoning is heuristic and encoded via `IndirectLocalPathEntry`; subtle ordering bugs can change whether lifetime extension is allowed.
  - The code intentionally mixes standard rules, Clang extensions, and GSL heuristics; false positives/negatives are possible for containers-of-owner/pointer patterns.
  - `checkExprLifetimeImpl` is large and multi-mode; changes for one `LifetimeKind` can affect others because they share traversal and path analysis.
  - AST mutation via `MTE->setExtendingDecl(...)` is powerful but easy to misuse.
- Study notes:
  - Start with `getEntityLifetime()` to understand when analysis should warn versus extend.
  - Then read `visitLocalsRetainedByReferenceBinding` and `visitLocalsRetainedByInitializer`; they define the reachable-object model.
  - Finally study `checkExprLifetimeImpl` as the policy layer translating paths into concrete diagnostics.
