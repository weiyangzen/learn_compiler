# Research: sources/llvm-project/clang/test/CodeGenCXX/conversion-function.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/conversion-function.cpp`
Assembly-focused legacy/XFAIL test for user-defined conversion operators, chained conversions through multiple classes, boolean/int contexts, and inherited conversion visibility. Key types are `S`, `X`, `Z`, `Y`, `O`, `XB`, and `Yb`; the file documents intended call chains, but as an XFAIL it is best read as a regression marker for old behavior rather than a stable contract.
