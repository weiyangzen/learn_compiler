# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility-global-new-delete.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-global-new-delete.cpp`
This is a focused test for `-fvisibility-global-new-delete=*` affecting the implicit declaration/definition visibility of global `operator delete(void*)`. The same definition is checked under hidden/default/protected/source modes; it is ABI surface policy, not behavior.
