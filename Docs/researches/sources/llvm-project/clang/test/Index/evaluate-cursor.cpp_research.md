# Research: sources/llvm-project/clang/test/Index/evaluate-cursor.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/evaluate-cursor.cpp`
Purpose: cursor-evaluation test for literals, macro expansions, large integer constants, `alignof`, `sizeof`, constexpr expressions, builtin macros, and non-evaluable constructs like VLAs. Study note: it mixes `-evaluate-cursor-at` and `-get-macro-info-cursor-at`, so it is the best visible map of libclang constant-evaluation capabilities and limits.
