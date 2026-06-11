# Research: sources/llvm-project/clang/test/CodeGenCXX/vector-splat-conversion.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vector-splat-conversion.cpp`
Purpose: check scalar-to-vector splats and boolean/vector conversion semantics for ext-vector and GCC vector types. `MandelbrotPolyCalcSIMD8`, `BoolConversion`, and `FloatToIntConversion` verify compile-time vector constants, `true` mapping to all-ones / `-1.0`, and scalar `fptosi` followed by insertelement+shufflevector splats. Integration role is vector ABI/IR formation correctness.
