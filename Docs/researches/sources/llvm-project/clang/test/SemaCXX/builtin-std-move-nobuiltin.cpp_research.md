# Research: sources/llvm-project/clang/test/SemaCXX/builtin-std-move-nobuiltin.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/builtin-std-move-nobuiltin.cpp`
Purpose: checks when Clang should stop treating `std::move` family as compiler builtins. Important symbols: local `std::move`, `move_if_noexcept`, `forward`, `forward_like`, `addr`, and macro-controlled `BUILTIN`. Dependencies/config: runs with builtin enabled, with `-fno-builtin`, with targeted `-fno-builtin-std-*`, and in freestanding mode. Integration role: proves the front-end either preserves user definitions or rewrites to builtin semantics based on flags. Risks/study notes: tightly bound to library-name recognition policy.
