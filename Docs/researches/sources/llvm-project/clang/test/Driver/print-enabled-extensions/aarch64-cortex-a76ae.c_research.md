# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a76ae.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a76ae.c`
Purpose: AE variant golden file for `-mcpu=cortex-a76ae`. The visible output is the same as `cortex-a76`, including `SSBS`, so it primarily verifies name handling rather than a new feature combination. Integration role: per-CPU regression coverage. Risk/study: if AE-specific extensions were ever introduced, this file would surface that change.
