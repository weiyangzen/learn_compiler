# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a65ae.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a65ae.c`
Purpose: AE variant check for `-mcpu=cortex-a65ae`. The visible feature set matches `cortex-a65`, including `SSBS`, so this file mostly validates model-name resolution rather than a distinct feature profile. Integration role: separate regression coverage for the AE spelling. Risk/study: useful if future AE tuning diverges from the non-AE core.
