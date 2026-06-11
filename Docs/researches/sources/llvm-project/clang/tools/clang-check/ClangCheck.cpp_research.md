# Research: sources/llvm-project/clang/tools/clang-check/ClangCheck.cpp

Source group: `group-006097-8a6e216702aa`
Grouped report: `Docs/researches/groups/group-006097-8a6e216702aa_research.md`

## `sources/llvm-project/clang/tools/clang-check/ClangCheck.cpp`
- Purpose: command-line tool that runs Clang tooling actions over sources from a compilation database.
- Important symbols/configuration: flags include `-ast-dump`, `-ast-list`, `-ast-print`, `-analyze`, `-analyzer-output-path`, `-fixit`, `-fix-what-you-can`, `-syntax-tree-dump`, `-tokens-dump`; custom classes `FixItOptions`, `FixItRewriter`, `ClangCheckFixItAction`, `DumpSyntaxTree`, and `ClangCheckActionFactory`.
- Dependencies/integration: built on `CommonOptionsParser`, `ClangTool`, AST consumer factories, static analyzer frontend action, and syntax-tree/token-buffer tooling; uses driver option help text to mirror real Clang flags.
- Integration role: selects one frontend action factory at runtime, adjusts tool arguments when running the analyzer, and otherwise defaults to syntax-only style AST work.
- Risks/study notes: `FixItRewriter::IncludeInDiagnosticCounts` deliberately suppresses fixed diagnostics from final counts, affecting exit-code semantics. The analyzer path strips `-fsyntax-only` manually, so argument-adjuster ordering matters.
