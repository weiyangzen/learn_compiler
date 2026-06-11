# Research: sources/llvm-project/clang/test/CodeGenCXX/template-arguments.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-arguments.cpp`
Large C++20 non-type template argument test spanning integers, unsigned wraparound, floating literals, enums, object pointers, subobject addresses, union members, member pointers, `_Complex` values, vector types, and reference NTTPs. The `id` helper is used to force runtime-style emission in the non-`constexpr` mode, while `CONST` checks the direct constant globals. This file is high-signal for mangling, structural value representation, constant evaluation, and subobject-address lowering.
