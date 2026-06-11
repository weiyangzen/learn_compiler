# Research: sources/llvm-project/clang/tools/clang-refactor/CMakeLists.txt

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-refactor/CMakeLists.txt`
Purpose: build recipe for `clang-refactor` plus its test-support source. Important configuration: links broad Clang frontend/tooling/refactoring libraries, including formatting, serialization, rewrite, and tooling refactoring core. Integration role: this is a source-transformation tool, so it depends on AST, tooling, and refactoring frameworks rather than backend pieces. Risks/study notes: `TestSupport.cpp` is compiled into the production tool, so test-only selection syntax is a supported code path.
