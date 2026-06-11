# Research: sources/llvm-project/clang/test/CodeGenCXX/vector-size-conditional.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vector-size-conditional.cpp`
This is a type-conversion stress test for the conditional operator when the condition is a vector type. `TwoVectorOps`, `TwoScalarOps`, and `OneScalarOp` verify vector elementwise truth tests (`icmp ne` against zero), scalar splatting, and scalar/vector usual arithmetic conversions across ints, floats, doubles, and long long vectors. Study note: it is a good reference for how Clang represents vectorized ternaries as `select <N x i1>`.
