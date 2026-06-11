# Research: sources/llvm-project/clang/test/CodeGenCXX/template-dependent-bind-temporary.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-dependent-bind-temporary.cpp`
Regression for a dependent expression where `char((digit < 10 ? '0' : 'a') + digit) + result;` constructs a temporary `string`. The only direct check is that `IntToString<char>` is emitted, so the focus is “don’t crash / bind and destroy the dependent temporary correctly.”
