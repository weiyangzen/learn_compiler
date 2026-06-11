# Research: sources/llvm-project/clang/test/CodeGen/2005-09-24-BitFieldCrash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2005-09-24-BitFieldCrash.c`
Purpose: regression for reading a bitfield nested inside a union alternative. Important symbols are `union tree_node`, `function_decl.built_in_class : 2`, and comparison `!= 0`; risk is deep aggregate path bitfield extraction.
