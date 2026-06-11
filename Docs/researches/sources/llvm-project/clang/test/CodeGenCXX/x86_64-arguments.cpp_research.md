# Research: sources/llvm-project/clang/test/CodeGenCXX/x86_64-arguments.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/x86_64-arguments.cpp`
Purpose: broad SysV x86_64 ABI test for aggregate splitting/coercion, member pointers, temporary materialization, byval fallbacks, packed bases, and large indirect returns. Important symbols are `f0_s*`-`f2_s*`, `s3_1`, member pointer cases `s4_mdp`/`s4_mfp`, and namespaces `PR7523`, `PR7742`, `PR5179`, `test5`-`test11`. Dependencies are x86_64 aggregate classifier and C++ object model lowering. Study note: this file is one of the best local catalogs of how inheritance, empties, and member-pointer fields perturb SysV argument passing.
