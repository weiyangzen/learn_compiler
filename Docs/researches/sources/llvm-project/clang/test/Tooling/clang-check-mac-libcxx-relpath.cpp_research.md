# Research: sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-relpath.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-check-mac-libcxx-relpath.cpp`
Purpose: same libc++ adjacency test as above, but with a relative compiler path in the compilation database. The source is only `#include <mock_vector>` and `vector v;`. Study note: it isolates path resolution from absolute path handling.
