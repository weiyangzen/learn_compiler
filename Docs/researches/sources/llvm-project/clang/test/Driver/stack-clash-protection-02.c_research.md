# Research: sources/llvm-project/clang/test/Driver/stack-clash-protection-02.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/stack-clash-protection-02.c`
Purpose: SystemZ-specific stack-clash-protection test that also checks the warning for inline asm clobbering the stack pointer. Important items are `-fstack-clash-protection` acceptance on `s390x-linux-gnu` and the emitted warning during LLVM IR generation; integration role is driver enablement plus safety diagnostics for problematic inline asm. Risk: the warning text is brittle but protects a real limitation.
