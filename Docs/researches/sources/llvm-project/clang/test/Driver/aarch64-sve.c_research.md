# Research: sources/llvm-project/clang/test/Driver/aarch64-sve.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-sve.c`
Purpose: tests base `+sve` enablement and optional matrix-multiply extensions `f32mm` and `f64mm`. Important behavior is that `f64mm` is never defaulted because it requires wider vectors, while `f32mm` can be requested or implied by architecture level. Risk/study: useful distinction between vector ISA presence and higher-level matrix features.
