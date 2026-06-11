# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-p0388-unbound-ary.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-p0388-unbound-ary.cpp`
Purpose: covers P0388 conversions between bounded and unbounded array references/pointers, comparing C++17 rejection with C++20 acceptance. Important symbols are overload sets in namespaces `One` through `Eight` that rank overloads involving `int(&&)[]`, `double(&&)[1]`, and nested array pointer types. Integration role is conversion ranking and list-initialization coverage; study the version-gated expected diagnostics to understand exactly what changed in C++20.
