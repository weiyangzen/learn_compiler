# Research: sources/llvm-project/clang/test/SemaCXX/lambda-call.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-call.cpp`
Purpose: checks explicit-object-parameter lambda call resolution and notes when the recursive call passes the wrong argument type. Symbols/config: `auto l = [](this auto& self, int) -> void { self("j"); };`. Dependencies/integration: C++23 call-operator resolution test. Risks/study: the explicit object parameter is not the failing part; the inner call’s `const char[2]` to `int` mismatch is.
