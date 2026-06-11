# Research: sources/llvm-project/clang/test/Misc/serialized-diags-really-long-text.cpp

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/serialized-diags-really-long-text.cpp`
Stress test for very long diagnostic text during template instantiation notes; `AReallyLoooo...Name` and recursive `MyTS` force long messages. Depends on serialized diagnostics not crashing or truncating badly. Risk/study: payload size/pathological formatting, not semantic correctness.
