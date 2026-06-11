# Research: sources/llvm-project/clang/test/SemaCXX/constexpr-explicit-object-lambda.cpp

Source group: `group-006066-43c005c6636d`
Grouped report: `Docs/researches/groups/group-006066-43c005c6636d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/constexpr-explicit-object-lambda.cpp`
Purpose: confirms C++23 explicit-object-parameter lambdas work in constexpr member functions, both with captured `this` and copied member state. `S::f1`-`f4` cover `this auto` and `this auto&&` variants. Integration role is modern lambda/object-parameter semantics in constant evaluation; risk is capture/object-parameter interaction.
