# Research: sources/llvm-project/clang/unittests/Tooling/RefactoringActionRulesTest.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/RefactoringActionRulesTest.cpp`
Purpose: tests refactoring rule composition, requirement evaluation, result dispatch, and descriptor metadata. Key symbols: `createReplacements`, `ReplaceAWithB`, `SelectionRequirement`, `ErrorRule`, `findOccurrences`, `FindOccurrences`, and `ExtractFunction::describe()`. Deps: refactoring core APIs, extract/rename support, replacement test context, LLVM errors. Role: specifies how `createRefactoringActionRule` wires requirements into source-change and symbol-occurrence rules and how diagnostics/errors propagate. Risks/study notes: YAML-string equality makes `AtomicChange` serialization brittle; note the typo `Cotnext` is local and harmless.
