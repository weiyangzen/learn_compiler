# Research: sources/llvm-project/clang/tools/clang-refactor/TestSupport.cpp

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-refactor/TestSupport.cpp`
Purpose: implements test-only selection parsing, grouped result comparison, and rewritten-source dumping for `clang-refactor`. Important symbols: `TestSelectionRangesInFile::foreachRange`, `TestRefactoringResultConsumer`, `findTestSelectionRanges`, and offset helpers that translate inline `range` comments into file offsets/source ranges. Dependencies: Clang `SourceManager`/`Lexer`, LLVM regex/line iteration/error utilities, and refactoring `AtomicChanges` application. Integration role: lets one refactoring invocation validate that multiple marked source ranges in a test file produce identical results or identical initiation errors. Risks/study notes: the parser intentionally flags suspicious `range`-like comments; offsets are computed from raw comments and newline scanning, so malformed markers can be subtle; the consumer exits on mismatch after printing diagnostics.
