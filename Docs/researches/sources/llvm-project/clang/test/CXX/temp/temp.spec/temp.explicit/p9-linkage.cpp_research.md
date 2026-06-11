# Research: sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p9-linkage.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p9-linkage.cpp`
IR linkage test for `extern template`. For `X0<int*>`, non-inline inline/member differences are checked in LLVM: some functions are `available_externally`, some remain declared, and free templates `f0`/`f1` show how `extern template` suppresses or preserves emitted definitions.
