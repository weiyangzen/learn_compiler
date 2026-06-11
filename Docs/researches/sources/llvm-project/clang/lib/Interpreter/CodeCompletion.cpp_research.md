# Research: sources/llvm-project/clang/lib/Interpreter/CodeCompletion.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Interpreter/CodeCompletion.cpp`
- Purpose: implements clang-repl code completion by running a syntax-only parse with access to prior interpreter state.
- Important symbols/configuration: `ReplCompletionConsumer`, `CompletionContextHandler`, `DotMemberAccessHandler`, `IncrementalSyntaxOnlyAction`, and `ExternalSource`. Completion filters by prefix, preferred type, and context kind; dot-member completion imports parent TU declarations/definitions so prior REPL variables and record methods are visible.
- Dependencies: AST importing, `ASTUnit`, `CompilerInstance`, `SyntaxOnlyAction`, preprocessor code-completion filter, `Sema`, and interpreter interfaces.
- Integration role: this augments the interpreter with interactive completion by creating a temporary parse over remapped input while projecting the live REPL AST as external visible storage.
- Risks/study notes: external decl importing is intentionally lossy on failure and drops unusable decls silently. Completion quality depends on `ExternalSource::completeVisibleDeclsMap` importing redecl chains and record definitions correctly; stale or failed imports mainly reduce suggestions rather than erroring.
