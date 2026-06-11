# Research: sources/llvm-project/clang/test/CodeGenCXX/bad-codegen-for-constexpr-structured-bindings.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/bad-codegen-for-constexpr-structured-bindings.cpp`
Regression test for constexpr structured binding lowering in C++26 tuple-like decomposition. It defines a minimal tuple protocol via `std::tuple_size`, `std::tuple_element`, and friend `get` on `Range<N>`, then checks that `static constexpr auto [I] = Range<1>()` becomes an internal constant `i8 0` and `f()` returns its address. Integration point is constant evaluation plus structured-binding storage creation; risk area is subtle interaction between tuple customization and static storage duration.
