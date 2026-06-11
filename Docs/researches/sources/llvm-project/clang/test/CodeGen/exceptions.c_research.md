# Research: sources/llvm-project/clang/test/CodeGen/exceptions.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/exceptions.c`
Purpose: generic exception/block codegen test for Apple Itanium EH and ARM SjLj EH, focused on `invoke` and landingpad generation around block captures. `test1` and `test2` are minimal probes; study note is personality choice varies by target/exception model.
