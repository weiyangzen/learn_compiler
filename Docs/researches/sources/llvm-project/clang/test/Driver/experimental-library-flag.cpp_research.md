# Research: sources/llvm-project/clang/test/Driver/experimental-library-flag.cpp

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/experimental-library-flag.cpp`
Purpose: checks `-fexperimental-library` reaches cc1 and links `-lc++experimental` only when using libc++ and not `-nostdlib++`. It also covers FreeBSD behavior. Role: library-selection policy for experimental libc++ components. Risk: stdlib detection/linker flag emission mismatch.
