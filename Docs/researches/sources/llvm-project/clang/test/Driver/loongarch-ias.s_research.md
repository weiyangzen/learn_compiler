# Research: sources/llvm-project/clang/test/Driver/loongarch-ias.s

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-ias.s`
Purpose: integrated-assembler counterpart to `loongarch-as.s`, ensuring cc1as receives the right `-target-abi`. Important checks cover both loongarch32 and loongarch64 defaults and explicit `-mabi`; integration role is driver-to-cc1as ABI propagation. Risk: again, scope is intentionally narrow and argument-oriented.
