# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringRuleContext.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringRuleContext.h`
- Shared execution context passed to refactoring rules: source manager, optional source selection, optional AST context, and cached AST selection storage.
- Also provides `createDiagnosticError` helpers that build `DiagnosticError` payloads using a local `PartialDiagnostic` allocator.
- Integration/risk: errors created from the context should not outlive it, and AST-dependent requirements must check `hasASTContext()` before use.
