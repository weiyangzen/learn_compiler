# Research: sources/llvm-project/clang/test/CodeGen/arm-byval-align.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-byval-align.c`
Purpose: checks byval ABI lowering for a struct with an `long long` member and bitfield. The key expectation is a parameter attribute `byval(%struct.foo) align 8`, proving Clang preserves the stronger alignment on the copied argument object. Integration role is ARM ABI correctness; risk is under-aligned byval copies causing runtime faults or ABI mismatches.
