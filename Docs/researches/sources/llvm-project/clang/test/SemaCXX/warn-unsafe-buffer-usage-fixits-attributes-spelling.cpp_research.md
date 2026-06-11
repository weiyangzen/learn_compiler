# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-attributes-spelling.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-attributes-spelling.cpp`
Purpose: tests how parameter-fixit generation chooses an attribute spelling for `[[clang::unsafe_buffer_usage]]`, preferring known macros when safe. Cases cover a command-line macro, plain spelling fallback, user-defined macros, function-like macros that cannot be reused, and “last defined macro wins” behavior. Integration role is user-facing source preservation: emitted fixes should match the project’s existing spelling conventions when possible. Study note: this is not about warning correctness, only textual fix-it quality.
