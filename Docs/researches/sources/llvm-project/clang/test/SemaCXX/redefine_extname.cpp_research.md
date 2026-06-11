# Research: sources/llvm-project/clang/test/SemaCXX/redefine_extname.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/redefine_extname.cpp`
Single-purpose test that `#pragma redefine_extname` is ignored for C++ functions and warns accordingly. The only symbol is `foo_cpp`, whose out-of-line definition triggers the warning. Integration role is pragma handling and language-mode gating; ABI relevance is explicit because the pragma changes external symbol names in C but must not in C++ here.
