# Research: sources/llvm-project/clang/test/CodeGen/asan-globals-alias.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-globals-alias.cpp`
Purpose: tests ASan/KASAN handling of aliased globals, recursive aliases, and a struct-array alias table. Important symbols are `aliased_global`, `__global_alias`, `global_alias_2`, `__global_alias_2_alias`, `joydev_ids`, and `__mod_joydev_ids_device_table`. Integration role is global instrumentation and alias preservation; risks are over-instrumenting aliases, counting aliases as separate globals, or changing alias definitions during ASan metadata generation.
