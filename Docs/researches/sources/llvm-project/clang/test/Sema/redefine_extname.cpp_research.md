# Research: sources/llvm-project/clang/test/Sema/redefine_extname.cpp

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/redefine_extname.cpp`
Comprehensive C++ behavior test for `#pragma redefine_extname`, with LLVM IR `FileCheck`. It shows renaming works for `extern "C"` functions/variables, warns for ordinary C++ globals, suppresses warnings in namespaces/classes, preserves warnings in `extern "C++"` and global-scope friends, and confirms local variables/parameters are unaffected. This file ties semantic rename rules to emitted symbol names.
