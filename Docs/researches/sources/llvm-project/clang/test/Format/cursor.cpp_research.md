# Research: sources/llvm-project/clang/test/Format/cursor.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/cursor.cpp`
Purpose: tests JSON cursor remapping from original to formatted text. Symbols/config: `-cursor=6`, expected `"Cursor": 3`. Deps/integration: clang-format cursor reporting API. Risks/study: consumers depend on exact post-format cursor positions.
