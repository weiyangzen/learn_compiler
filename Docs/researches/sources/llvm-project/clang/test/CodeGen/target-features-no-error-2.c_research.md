# Research: sources/llvm-project/clang/test/CodeGen/target-features-no-error-2.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/target-features-no-error-2.c`
Purpose: positive control for feature-compatible flattening. Both `foo` and `bar` require `sse4.1`, so `bar` calling `foo` under `flatten` should be accepted. Risk is false-positive feature mismatch diagnostics.
