# Research: sources/llvm-project/clang/test/CodeGen/asan-use-after-return.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-use-after-return.cpp`
Purpose: verifies IR differences for `-fsanitize-address-use-after-return={runtime,always,never}`. Important symbols are `function1`, `main`, and the expected calls/loads around `__asan_option_detect_stack_use_after_return`, `__asan_stack_malloc_0`, and `__asan_stack_malloc_always_0`. Integration role is ASan stack instrumentation policy; risks are selecting the wrong runtime/always path or leaving forbidden helper references in the IR.
