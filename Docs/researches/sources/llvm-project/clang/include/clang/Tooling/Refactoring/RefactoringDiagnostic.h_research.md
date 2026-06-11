# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringDiagnostic.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringDiagnostic.h`
- Thin forwarding header that exposes refactoring diagnostics by including `clang/Basic/DiagnosticRefactoring.h`.
- No logic here; it exists to keep refactoring-layer includes stable.
- Integration role is purely organizational.
