# Research: sources/llvm-project/clang/test/CodeGen/2007-04-05-PadBeforeZeroLengthField.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-04-05-PadBeforeZeroLengthField.c`
Purpose: regression for flexible-array-like zero-length union member after an aligned union. Key symbols are `union A objects[]; array->objects[k] = objects[k];`; integration is layout and indexed assignment.
