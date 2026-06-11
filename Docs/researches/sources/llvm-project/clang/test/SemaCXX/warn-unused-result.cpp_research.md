# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-result.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-result.cpp`
Core unused-result coverage for GNU/Clang attributes and `[[nodiscard]]` on functions, methods, types, constructors, typedefs, templates, inheritance, and custom messages. Important behavior: function-level attributes override type-level ones, explicit `(void)` suppresses warnings, and type attributes on derived classes are not inherited. Risks/study notes are the deliberate differences between GNU `warn_unused`, GNU/Clang `warn_unused_result`, and standard `nodiscard`.
