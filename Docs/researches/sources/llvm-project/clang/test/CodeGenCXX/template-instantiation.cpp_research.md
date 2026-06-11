# Research: sources/llvm-project/clang/test/CodeGenCXX/template-instantiation.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-instantiation.cpp`
Comprehensive extern-template and explicit-instantiation regression suite covering vtable emission, implicit member emission despite `extern template`, suppression of unnecessary members, friend-function definitions inside templates, and side-effectful static member initializers in unevaluated contexts. The named namespaces (`test0`-`test4`, `PR8505`, `PR10001`, `PR10666`) each exercise a distinct instantiation rule. This is a strong reference for when Clang should emit definitions versus declarations only.
