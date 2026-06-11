# Research: sources/llvm-project/clang/test/VFS/Inputs/Nonmodular/umbrella.h

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/Inputs/Nonmodular/umbrella.h`
Purpose: umbrella header for the `Nonmodular` framework fixture. It guards itself and includes `<Nonmodular/A.h>`, making module/overlay include resolution the central behavior. Study note: this is the include chain root in the nonmodular test.
