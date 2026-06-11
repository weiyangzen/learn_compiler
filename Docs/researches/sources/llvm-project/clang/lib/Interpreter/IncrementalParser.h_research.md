# Research: sources/llvm-project/clang/lib/Interpreter/IncrementalParser.h

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Interpreter/IncrementalParser.h`
- Purpose: declares the incremental parser abstraction used by the interpreter and CUDA device parser.
- Important symbols/configuration: stores persistent `Sema`, `Parser`, `ASTConsumer`, input counter, owning `IncrementalAction`, and PTU list; exposes `Parse`, `CleanUpPTU`, and `RegisterPTU`.
- Dependencies: LLVM `StringRef`, `Module`, `Error`, plus forward declarations for parser/frontend types and `PartialTranslationUnit`.
- Integration role: common API surface for parsing code fragments into PTUs in both host and device interpreter paths.
- Risks/study notes: `ParseOrWrapTopLevelDecl` is private and centralizes parser state transitions, so subclasses extend behavior around `Parse` rather than the parse loop itself.
