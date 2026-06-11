# Research: sources/llvm-project/clang/test/Driver/loongarch-as.s

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-as.s`
Purpose: tests that external assembler invocations for LoongArch receive the correct `-mabi`. Important config is `-fno-integrated-as` plus `FileCheck -DABI=*`; integration role is driver-to-GNU-assembler ABI flag forwarding. Risk: only ABI forwarding is covered, not other LoongArch assembler flags.
