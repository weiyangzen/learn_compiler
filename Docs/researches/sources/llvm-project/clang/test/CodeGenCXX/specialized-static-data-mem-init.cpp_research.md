# Research: sources/llvm-project/clang/test/CodeGenCXX/specialized-static-data-mem-init.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/specialized-static-data-mem-init.cpp`
Checks that a template static data member with dynamic initialization emits both the object and its guard variable for a specialization like `C<int>::needs_guard`. It integrates template instantiation with guarded static initialization support.
