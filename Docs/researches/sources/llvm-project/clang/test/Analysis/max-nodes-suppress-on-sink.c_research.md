# Research: sources/llvm-project/clang/test/Analysis/max-nodes-suppress-on-sink.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/max-nodes-suppress-on-sink.c`
Purpose: verifies that “suppress on sink” bug types, especially malloc leaks, stay suppressed even when exploration stops early due to `-analyzer-config max-nodes=12`. Dependencies are `core`, `unix.Malloc`, and `debug.ExprInspection`; test shapes include same-block `exit`, branched `exit`, loops, and unreachable successors to ensure node-budget truncation does not create false leak reports. Risk/study note: `test_loop_with_sink` documents the boundary where a maybe-sink must not suppress the leak.
