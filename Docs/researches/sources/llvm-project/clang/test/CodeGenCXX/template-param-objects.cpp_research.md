# Research: sources/llvm-project/clang/test/CodeGenCXX/template-param-objects.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-param-objects.cpp`
Baseline cross-ABI test for structural NTTP objects, pointer results from `begin/end`, and an anonymous-namespace structural type. The most important visible differences are Itanium vs MS ABI symbol names and that the anonymous-namespace parameter object is internal and non-COMDAT. Good study file for “what exact global is created for a structural NTTP value?”
