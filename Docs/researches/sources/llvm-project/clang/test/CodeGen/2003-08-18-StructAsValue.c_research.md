# Research: sources/llvm-project/clang/test/CodeGen/2003-08-18-StructAsValue.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-18-StructAsValue.c`
Purpose: regression for conditional operator returning structs by value. Key symbols are `event_t foo = {1}, bar = {2}; return X ? foo : bar;`; risk is aggregate select lowering.
