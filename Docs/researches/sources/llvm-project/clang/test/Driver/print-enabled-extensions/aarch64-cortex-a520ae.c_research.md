# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a520ae.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a520ae.c`
Purpose: AE variant coverage for `-mcpu=cortex-a520ae`. The visible output matches `cortex-a520`, so the file primarily proves the AE model name maps to the same current extension set under the driver printer. Integration role: per-model acceptance and regression guard. Risk/study: if AE-specific differences ever appear, this file is where that divergence becomes explicit.
