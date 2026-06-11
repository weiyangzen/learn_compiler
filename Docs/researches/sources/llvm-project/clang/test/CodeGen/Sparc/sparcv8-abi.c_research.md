# Research: sources/llvm-project/clang/test/CodeGen/Sparc/sparcv8-abi.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/Sparc/sparcv8-abi.c`
Purpose: ABI conformance test for SPARC V8 handling of complex types and long double. Important symbols are `p/q/r/s/t`, whose signatures check byval passing, `sret` lowering, and `inreg` use for `_Complex long double`. Integration role is to lock down frontend ABI decisions visible in LLVM IR function signatures. Risk/study note: bodies are trivial, so only calling convention shape is exercised.
