# Research: sources/llvm-project/clang/test/Parser/warn-misleading-indentation.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/warn-misleading-indentation.cpp`
- Purpose: large warning-quality suite for `-Wmisleading-indentation` in C and C++.
- Key details: tests `if`/`else`/`for`/`while`, `if constexpr`, labels, tabs with different `-ftabstop` settings, macros, returns/gotos, and cases that should not warn. `WITH_WARN`, `CXX17`, and `TAB_SIZE` control the expected diagnostics.
- Integration/risk/study notes: heavily heuristic; useful for studying how indentation-based warnings interact with actual parse tree structure.
