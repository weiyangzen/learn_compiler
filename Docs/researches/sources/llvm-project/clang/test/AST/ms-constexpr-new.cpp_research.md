# Research: sources/llvm-project/clang/test/AST/ms-constexpr-new.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ms-constexpr-new.cpp`
MSVC-compat AST-dump regression for `[[msvc::constexpr]]` on placement `operator new` and an attributed statement inside `construct_at`. It verifies both declaration-level and statement-level `MSConstexprAttr` nodes and uses `static_assert` to show the construct participates in constant evaluation.
