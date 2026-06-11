# Research: sources/llvm-project/clang/test/SemaCXX/warn-zero-nullptr.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-zero-nullptr.cpp`
Primary zero-as-null-pointer suite across raw pointers, function pointers, member pointers, macros, `NULL`, templates, default arguments, system-header macro suppression, and `decltype(nullptr)` casts. Integration role is diagnostic placement and system-header hygiene. The embedded FIXMEs show some template default-argument warnings are intentionally known to be over-eager.
