# Research: sources/llvm-project/clang/test/CodeGenCXX/2003-11-02-WeakLinkage.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2003-11-02-WeakLinkage.cpp`
Old regression ensuring inline template instantiations use `linkonce` rather than weak linkage. `thefunc<int>()` is the probe; integration role is template codegen linkage policy.
