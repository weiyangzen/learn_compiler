# Research: sources/llvm-project/clang/test/DebugInfo/CXX/nested-exprs.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/nested-exprs.cpp`
Compares non-nested, nested, and column-aware expression location strategies across many constructs: arithmetic chains, multi-decls, loops, `if`, call nesting, range-for, short-circuit `&&`, and returns. This is a policy regression suite for how much source structure Clang preserves in `DILocation`s on different targets/options, and its study value is in the side-by-side `NONEST`/`NESTED`/`COLUMNS` expectations.
