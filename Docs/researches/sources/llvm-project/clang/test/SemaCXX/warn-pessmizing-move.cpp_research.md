# Research: sources/llvm-project/clang/test/SemaCXX/warn-pessmizing-move.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-pessmizing-move.cpp`
Purpose: tests `-Wpessimizing-move` when `std::move` blocks copy elision in returns, initialization, and call arguments. Key dependencies are a local `std::move` model, macro/no-fix-it cases, parentheses variants, template-dependent vs non-dependent returns, and parseable fix-its; integration is value-category analysis and macro hygiene for safe fix suggestions.
