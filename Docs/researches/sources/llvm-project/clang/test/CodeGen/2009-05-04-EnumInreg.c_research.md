# Research: sources/llvm-project/clang/test/CodeGen/2009-05-04-EnumInreg.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-05-04-EnumInreg.c`
Purpose: ABI regression ensuring enum arguments use `inreg` under i686 Darwin `-mregparm 3`. Key symbol is `enum kobject_action action` in `kobject_uevent`.
