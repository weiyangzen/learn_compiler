# Research: sources/llvm-project/clang/test/CIR/CodeGen/defaultarg.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/defaultarg.cpp`
Checks callsite materialization of default arguments for a referenced scalar (`bar(const int &i = 42)`) and a constructor default parameter (`S(int n = 2)`). The visible ABI-relevant detail is temporary storage for the reference default and direct constant argument passing for the ctor call.
