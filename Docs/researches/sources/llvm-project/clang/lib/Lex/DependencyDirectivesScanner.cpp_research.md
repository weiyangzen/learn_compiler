# Research: sources/llvm-project/clang/lib/Lex/DependencyDirectivesScanner.cpp

Source group: `group-004945-7cf63b13829a`
Grouped report: `Docs/researches/groups/group-004945-7cf63b13829a_research.md`

## `sources/llvm-project/clang/lib/Lex/DependencyDirectivesScanner.cpp`
- Purpose: fast dependency scanner that lexes only directive-relevant tokens (`#define`, includes/imports, module directives, conditional structure around them) rather than running the full preprocessor.
- Important symbols/configuration: `Scanner` wraps a raw `Lexer` configured by `getLangOptsForDepScanning`; directive state is tracked via `CurDirToks` and `DirsWithToks`; exported helpers are `scanSourceForDependencyDirectives`, `printDependencyDirectivesAsSource`, `scanInputForCXX20ModulesUsage`, and `isPreprocessedModuleFile`.
- Dependencies/integration: uses low-level lexer/token APIs, diagnostics, pragma helpers, and a custom token stream in `clang::dependency_directives_scan` so later replay can rebuild only the directive subset needed for include dependency evaluation.
- Risks/study notes: correctness depends on a large amount of manual character skipping for comments, escaped newlines, raw strings, and module syntax; code explicitly notes language-mode mismatches and missing C11/C++11 literal coverage; the scanner preserves enough token spelling for replay, including cleaned identifiers/string literals.
