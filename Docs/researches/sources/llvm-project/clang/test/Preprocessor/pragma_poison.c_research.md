# Research: sources/llvm-project/clang/test/Preprocessor/pragma_poison.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/pragma_poison.c`
Purpose: tests `#pragma GCC poison` effects on identifiers, including interaction with macros defined before/after poisoning and `_Pragma` from macro expansion. Important symbols are `rindex`, `BAR` poisoning `XYZW`, and `strrchr` remapped to poisoned `rindex2`. Integration role: checks poison diagnostics fire only on post-poison token uses, not retroactively through earlier macro definitions. Study note: the timing of poisoning relative to macro definition is the key rule.
