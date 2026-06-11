# Research: sources/llvm-project/clang/test/Index/retain-target-options.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/retain-target-options.c`
Purpose: ensure target feature flags survive source load and reparses. The preprocessor probes `__SSE4_1__` and emits `#error SSE4_1 used`; `RUN` invokes `c-index-test` with `-target x86_64-apple-darwin10.0.0 -msse4.1` in load and reparse modes, and `CHECK` requires the error. Study note: this is a configuration-retention test, not a semantics test.
