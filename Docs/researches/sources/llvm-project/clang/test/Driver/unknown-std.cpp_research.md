# Research: sources/llvm-project/clang/test/Driver/unknown-std.cpp

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/unknown-std.cpp`
C++ / ObjC++ / CUDA / HIP counterpart to the invalid-`-std` diagnostic test. It verifies the supported standard list and aliases from `c++98` through `c++26`/`c++2c`, so it protects language-mode help text across multiple frontends sharing C++ standard parsing.
