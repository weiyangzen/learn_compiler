# Research: sources/llvm-project/clang/include/clang/Basic/DiagnosticRefactoringKinds.td

Source group: `group-004790-cffcb4763d39`
Grouped report: `Docs/researches/groups/group-004790-cffcb4763d39_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticRefactoringKinds.td`
- Purpose: TableGen source defining the refactoring diagnostic catalog currently visible in this subset.
- Important symbols/configuration: top-level `let Component = "Refactoring"` and `let CategoryName = "Refactoring Invocation Issue"`. The visible diagnostics are all `Error`s, covering missing selection, no symbol at location, invalid AST overlap, selection outside function/method body, extraction of too-simple expressions, and prohibited-expression extraction.
- Dependencies: uses the same diagnostic TableGen vocabulary as other Clang diagnostic kind files (`Error<...>`, component/category scoping), but the visible set is intentionally small and specialized.
- Integration role: provides the user-facing validation layer for initiating refactoring actions. The messages suggest front-end refactoring commands depend on these IDs to reject invalid selections before transformation proceeds.
- Risks: these diagnostics look tightly coupled to tooling and editor workflows where exact failure reasons matter. Message churn can degrade UX or break tests that assert specific refactoring failures. The narrow catalog also means missing coverage is easy to notice when new refactoring entry points are added.
- Study notes: compared with parse/sema catalogs, this file is domain-focused and invocation-oriented. It is a good place to map refactoring preconditions because each error corresponds to a concrete rejected selection state.
