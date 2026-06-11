# Research: sources/llvm-project/clang/test/Index/visibility.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/visibility.c`
Purpose: lower-level attribute indexing test for visibility across targets. Functions `default_visibility`, `hidden_visibility`, and `protected_visibility` use explicit visibility attributes; `RUN` compares Linux and Darwin, where `protected` is expected to stay `protected` on Linux but degrade to `default` on Darwin. Study note: this captures target-dependent ABI interpretation of the same source attribute.
