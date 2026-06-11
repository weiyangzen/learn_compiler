# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringResultConsumer.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RefactoringResultConsumer.h`
- Result sink interface for all refactoring actions.
- Consumers must handle `llvm::Error`; optional typed handlers exist for `AtomicChanges` and `SymbolOccurrences`, with unsupported result kinds defaulting to a generated `StringError`.
- Study note: this makes result-type support explicit at the consumer boundary.
