# Research: sources/llvm-project/clang/test/Lexer/cxx20-module-directive.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/cxx20-module-directive.cpp`
Purpose: checks preprocessing treatment of `export module` / `export import` as module directives, while ordinary `import` identifiers remain normal after macro expansion. Important symbols/config: `FileCheck` expects `export __preprocessed_module M;`, `export __preprocessed_import K;`, then later `import m;` remains ordinary because `EMP` macro precedes it. Dependencies/integration: tests lexer/preprocessor module-directive recognition in C++20. Risks/study notes: directive recognition is contextual and sensitive to preprocessing state.
