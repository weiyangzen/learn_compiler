# Research: sources/llvm-project/clang/test/Misc/time-passes.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/time-passes.c`
Tests `-ftime-report`, per-pass/per-run variants, JSON timers, redirected info output, and `-stats-file-timers`. Symbol `foo` just ensures some optimization passes run. Risk/study: depends on pass manager naming (`InstCombinePass`) and report schema keys.
