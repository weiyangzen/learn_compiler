# Research: sources/llvm-project/clang/test/OpenMP/split_teams_nesting.cpp

Source group: `group-005916-364459b1abe1`
Grouped report: `Docs/researches/groups/group-005916-364459b1abe1_research.md`

## `sources/llvm-project/clang/test/OpenMP/split_teams_nesting.cpp`
Negative nesting test: `split` is rejected when closely nested inside `teams`. The file is intentionally tiny; the key contract is the expected error `region cannot be closely nested inside 'teams' region`. Dependencies are OpenMP nesting rules, not codegen. Risk is accidental acceptance of unsupported nesting that backends/runtime may not handle.
