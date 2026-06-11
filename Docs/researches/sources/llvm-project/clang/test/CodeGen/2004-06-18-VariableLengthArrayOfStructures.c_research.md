# Research: sources/llvm-project/clang/test/CodeGen/2004-06-18-VariableLengthArrayOfStructures.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-06-18-VariableLengthArrayOfStructures.c`
Purpose: smoke test for VLA of empty structs. Key code is `struct S comps[a]; comps[0];`; risk is zero-sized element/VLA handling.
