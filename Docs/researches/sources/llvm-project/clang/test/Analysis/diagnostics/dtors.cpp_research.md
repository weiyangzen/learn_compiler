# Research: sources/llvm-project/clang/test/Analysis/diagnostics/dtors.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/diagnostics/dtors.cpp`
Text-diagnostic regression around use-after-free after `delete p.get()`. `smart_ptr::get()` depends on field `x`, so the file checks that destructor-related path notes remain stable and the analyzer does not crash or lose the constraint that makes the second `get()` return freed memory.
