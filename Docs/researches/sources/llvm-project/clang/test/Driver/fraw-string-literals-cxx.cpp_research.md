# Research: sources/llvm-project/clang/test/Driver/fraw-string-literals-cxx.cpp

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fraw-string-literals-cxx.cpp`
Tests warning behavior of `-fraw-string-literals` and `-fno-raw-string-literals` across pre-C++11 and post-C++11 language modes. The key contract is that the flags are only meaningful before C++11, so later standards trigger “ignoring” diagnostics rather than cc1 mode changes.
