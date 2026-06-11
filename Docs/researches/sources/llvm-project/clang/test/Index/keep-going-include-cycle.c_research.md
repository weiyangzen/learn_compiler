# Research: sources/llvm-project/clang/test/Index/keep-going-include-cycle.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/keep-going-include-cycle.c`
Keep-going preprocessing test through an include cycle. It includes external `cycle.h` and `foo.h`, runs with `CINDEXTEST_KEEP_GOING=1`, and expects both the cycle diagnostic and successful discovery of `global_var` from the later header. Integration is “diagnose but continue preprocessing.”
