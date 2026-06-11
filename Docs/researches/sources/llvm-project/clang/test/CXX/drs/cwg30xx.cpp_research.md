# Research: sources/llvm-project/clang/test/CXX/drs/cwg30xx.cpp

Source group: `group-005094-4df97a408e6c`
Grouped report: `Docs/researches/groups/group-005094-4df97a408e6c_research.md`

## `sources/llvm-project/clang/test/CXX/drs/cwg30xx.cpp`
Purpose: tiny grouped file for 3000-series issues currently covered. Important symbols/config: `cwg3005` checks duplicate parameter name `_` and inner-scope redefinition, `cwg3035` checks lambda in static anonymous union initializer. Dependencies/integration: pure diagnostics, with `cwg3035` guarded for C++11+. Risks/study notes: sparse and comment-marked with `FIXME`; likely intended as a placeholder file that will grow.
