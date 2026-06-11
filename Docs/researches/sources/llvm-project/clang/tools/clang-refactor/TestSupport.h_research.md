# Research: sources/llvm-project/clang/tools/clang-refactor/TestSupport.h

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-refactor/TestSupport.h`
Purpose: declarations for the test selection/range model used by `clang-refactor` test mode. Important symbols: `TestSelectionRange`, `TestSelectionRangesInFile`, and `findTestSelectionRanges`. Dependencies: `ToolRefactoringResultConsumer.h`, Clang source-location types, LLVM error/container utilities. Integration role: public boundary between the main refactor driver and its test-only grouping/consumer machinery. Risks/study notes: comments document the mini-language for inline `range` commands and the intentional exit-code behavior difference during grouped testing.
