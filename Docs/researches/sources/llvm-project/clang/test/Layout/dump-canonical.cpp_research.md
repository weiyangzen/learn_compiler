# Research: sources/llvm-project/clang/test/Layout/dump-canonical.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/dump-canonical.cpp`
Purpose: tests `-fdump-record-layouts` versus `-fdump-record-layouts-canonical`. Important symbols: typedefs `foo_t`, `bar_t`, structs `a`, `c`. Integration: ensures canonical mode strips typedef sugar and prints `long`. Risk/study: output-format regression test for layout dumps.
