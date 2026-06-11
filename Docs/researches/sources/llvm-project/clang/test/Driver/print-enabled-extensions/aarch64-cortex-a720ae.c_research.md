# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a720ae.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a720ae.c`
Purpose: AE variant check for `-mcpu=cortex-a720ae`. The visible output matches `cortex-a720`, so the file mainly ensures the AE model name prints the same extension table. Integration role: regression coverage at the naming layer. Risk/study: duplicated golden output is acceptable here because the interface under test is the CPU selector.
