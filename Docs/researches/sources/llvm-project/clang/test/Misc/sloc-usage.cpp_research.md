# Research: sources/llvm-project/clang/test/Misc/sloc-usage.cpp

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/sloc-usage.cpp`
`#pragma clang __debug sloc_usage` test for source-location address-space accounting with direct include, repeated include, macros, and builtins. Uses `FOO` and `EQUALS` from included headers. Risk/study: percentages/byte counts can shift with AST/source-manager changes.
