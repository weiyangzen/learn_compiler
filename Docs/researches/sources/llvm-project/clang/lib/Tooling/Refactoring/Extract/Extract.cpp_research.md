# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/Extract/Extract.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/Extract/Extract.cpp`

- Purpose: implements the work-in-progress “extract function” refactoring rule.
- Important symbols: `isSimpleExpression`, `computeFunctionExtractionLocation`, `ExtractFunction::describe`, `initiate`, `createSourceReplacements`.
- Core logic: validates that selection is inside function-like code, rejects trivial expressions and Objective-C property setters, derives extracted source range/return type, computes insertion point, creates one `AtomicChange` that inserts a new `static` function and replaces the original selection with a call.
- Dependencies: AST context/types/decls/exprs, `Rewriter`, source-extraction semicolon policy, refactoring framework.
- Integration role: concrete refactoring action implementation wired by `RefactoringActions.cpp`.
- Risks: heavily incomplete by its own comments: no variable capture, no parameter synthesis, no `this/self` handling, no meaningful code rewriting, limited method extraction support, macro-awareness missing. Current output is likely only safe for narrow cases.
- Study notes: treat as scaffold rather than mature logic; the reliable parts are validation and the basic edit-shape generation.
