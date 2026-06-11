# Research: sources/llvm-project/clang/test/Driver/target-abi-cc1as.s

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/target-abi-cc1as.s`
Purpose: ensures `-cc1as` accepts `-target-abi` for MIPS instead of rejecting it as unknown. This is a focused assembler-interface regression test between the driver and assembler frontend. Risk: narrow, but assembler option parity matters for direct tool invocation.
