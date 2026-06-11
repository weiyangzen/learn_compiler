# Research: sources/llvm-project/clang/test/CodeGenCXX/auto-variable-template.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/auto-variable-template.cpp`
Exercises codegen for C++14 variable templates, both namespace-scope (`vtemplate<int>`) and member variable templates (`pack<char>::some_boolean_cx_value<int>`). Important symbols are `struct f`, template variable `vtemplate`, and `pack<T>::some_boolean_cx_value`; checks assert `linkonce_odr` emission of the instantiated global and direct calls/returns from `main`, `usage`, and `otherusage`. This integrates with Clang template instantiation and ODR linkage rules; study note is that member variable templates are tested through both type and object access to ensure identical constant codegen.
