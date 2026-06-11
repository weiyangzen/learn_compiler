# Research: sources/llvm-project/clang/test/Analysis/ftime-trace-no-init.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/ftime-trace-no-init.cpp`
- Purpose: no-crash regression for `-ftime-trace` with an empty anonymous struct global.
- Important symbols: `struct {} a;`.
- Integration/risk notes: tied to GH-139779; ensures trace generation does not assume normal initialization metadata exists.
