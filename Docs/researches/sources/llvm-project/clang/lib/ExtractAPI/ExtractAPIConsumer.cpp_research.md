# Research: sources/llvm-project/clang/lib/ExtractAPI/ExtractAPIConsumer.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/ExtractAPI/ExtractAPIConsumer.cpp`
Wires ExtractAPI into the frontend: it normalizes include names, synthesizes an input buffer of `#include`/`#import` directives for batch extraction, filters declarations/macros to known input files, loads ignore lists, and emits symbol graphs at end-of-file. Key pieces are `getRelativeIncludeName`, `LocationFileChecker`, `BatchExtractAPIVisitor`, `MacroCallback`/`APIMacroCallback`, `ExtractAPIAction::PrepareToExecuteAction`, and `CreateASTConsumer`; dependencies span `CompilerInstance`, preprocessor callbacks, `ExtractAPIVisitor`, `SymbolGraphSerializer`, header maps/framework path handling, and diagnostics. Risks/study notes: include-name recovery is path/search-order sensitive, extraction scope is intentionally limited to known inputs, and macro collection happens at `EndOfMainFile`, so this file is the main policy gate for “what counts as part of the API”.
