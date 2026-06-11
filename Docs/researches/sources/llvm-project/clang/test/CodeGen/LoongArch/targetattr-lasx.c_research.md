# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/targetattr-lasx.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/targetattr-lasx.c`
Purpose: verifies that enabling `target("lasx")` on a function also implies `lsx`; the only symbol is `testlasx`, with IR expected to carry `"target-features"="+64bit,+lasx,+lsx"` under a compilation that globally disables `lsx`; integration role is locking target-feature implication rules; risk/study note: the test is minimal and only checks attribute presence, not codegen using LASX instructions.
