# Research: sources/llvm-project/clang/test/CodeCompletion/included-symlinks.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/included-symlinks.cpp`
Checks include completion over symlinked headers and symlinked directories. Suggestions should include `foo.h`, `foobar.h`, and directory `myproj/`, so this guards against dropping symlink entries from filesystem enumeration.
