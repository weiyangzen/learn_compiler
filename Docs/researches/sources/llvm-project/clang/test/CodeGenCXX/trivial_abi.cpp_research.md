# Research: sources/llvm-project/clang/test/CodeGenCXX/trivial_abi.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/trivial_abi.cpp`
Large ABI test for `[[trivial_abi]]`, contrasting small and large nontrivial types, interactions with virtual dispatch thunks, parameter passing, return passing, exception cleanup ownership, and nested/member composition. `Small`, `Large`, `Trivial`, `NonTrivial`, and the various `test*` functions are the core. This file is highly ABI-sensitive because a wrong classification changes calling conventions and destruction responsibility.
