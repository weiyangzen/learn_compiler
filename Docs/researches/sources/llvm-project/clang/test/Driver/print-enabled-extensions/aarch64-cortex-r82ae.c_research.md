# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-r82ae.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-r82ae.c`
Purpose: AE variant coverage for `-mcpu=cortex-r82ae`. The visible feature list matches `cortex-r82`, so the file ensures the alternative CPU name prints the same real-time-oriented extension set. Integration role: protects target-name coverage. Risk/study: useful if the implementation ever splits safety/AE features from the base R82 profile.
