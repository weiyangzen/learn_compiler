# Research: sources/llvm-project/clang/test/InterfaceStubs/XlinkerInputArgs.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/XlinkerInputArgs.cpp`
Purpose: checks `-Xlinker` arguments survive driver forwarding when emitting interface stubs. Important config: `-### -Xlinker -Bsymbolic -emit-interface-stubs`; checks presence and single occurrence of `Bsymbolic`. Integration: driver argument serialization test. Risk/study: this catches duplication or dropping of raw linker args.
