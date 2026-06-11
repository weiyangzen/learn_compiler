# Research: sources/llvm-project/clang/include/clang/Lex/DependencyDirectivesScanner.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/DependencyDirectivesScanner.h`
- Purpose: declares a reduced preprocessor scan path that extracts only dependency-relevant directives from source, intended to minimize work for include/dependency discovery.
- Key symbols: `dependency_directives_scan::Token` stores source offsets, length, `tok::TokenKind`, and flags; `DirectiveKind` enumerates tracked directives and C++20/module forms; `Directive` groups token slices by directive kind.
- Entry points: `scanSourceForDependencyDirectives`, `printDependencyDirectivesAsSource`, `scanInputForCXX20ModulesUsage`, `isPreprocessedModuleFile`, plus abstract `DependencyDirectivesGetter` for per-file retrieval.
- Dependencies/integration: tied to `SourceLocation`, clang token kinds, diagnostics, and `FileManager`; `Lexer` explicitly includes this header, so dependency-scanning mode is part of normal lexing infrastructure.
- Risks/study notes: token/directive payloads are offset-based views into original input, so consumers must preserve source buffer lifetime and correctly interpret `tokens_present_before_eof` / `pp_eof`; only interface is visible here, not scanning rules.
