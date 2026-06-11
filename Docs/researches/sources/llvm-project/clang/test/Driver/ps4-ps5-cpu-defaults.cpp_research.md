# Research: sources/llvm-project/clang/test/Driver/ps4-ps5-cpu-defaults.cpp

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/ps4-ps5-cpu-defaults.cpp`
Purpose: verifies default CPU selection for console targets. Important symbols are `"-target-cpu" "btver2"` for PS4 and `"-target-cpu" "znver2"` for PS5, plus explicit absence of `-tune-cpu`. Integration role: ensures platform toolchains pin actual CPU models instead of generic tuning. Risk/study note: compact but ABI/perf relevant because default CPU changes affect generated code.
