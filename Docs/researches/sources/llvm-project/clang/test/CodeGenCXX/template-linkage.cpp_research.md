# Research: sources/llvm-project/clang/test/CodeGenCXX/template-linkage.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-linkage.cpp`
Tests linkage of explicit template instantiations for members, whole classes, functions, and inline functions, plus a case involving a local class used as a template argument to a member function. It also checks that an `extern template` base/derived pair does not suppress an actually needed destructor. Primary risks are wrong `weak_odr` vs external linkage and mangling/linkage of local-type instantiations.
