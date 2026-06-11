# Research: sources/llvm-project/clang/test/CodeGen/profile-continuous.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/profile-continuous.c`
Purpose: checks that `-fprofile-continuous` prefixes the profile filename with `%c` across LLVM IRPGO, CSIRPGO, and Clang PGO modes, respecting custom paths. Important symbol is `foo`; dependencies are profile instrumentation modes and runtime-counter-relocation option. Integration role: validates runtime profile-file naming policy in emitted globals; risk is option-policy dependent.
