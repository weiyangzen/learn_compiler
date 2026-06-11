# Research: sources/llvm-project/clang/test/SemaCXX/return-stack-addr-2.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/return-stack-addr-2.cpp`
Checks warnings for returning addresses/references tied to temporaries and parameters, especially through default arguments and reference extension. Symbols in `LocalTemporary` (`int4`–`int9`) show which bindings are diagnosed as local temporary or stack-parameter escapes, while `PR26599` provides template-based no-crash coverage. Integration role is escape analysis for return-local-address diagnostics; study note is that the file distinguishes temporary lifetime extension from safe pointer-return cases.
