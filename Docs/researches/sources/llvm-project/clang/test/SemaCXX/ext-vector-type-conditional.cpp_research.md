# Research: sources/llvm-project/clang/test/SemaCXX/ext-vector-type-conditional.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ext-vector-type-conditional.cpp`
- Purpose: tests GNU/Clang vector conditional operator semantics for extended vector types, including condition convertibility, operand compatibility, result typing, template dependence, and incompatibility with GCC-style `vector_size` vectors.
- Important configuration: `x86_64-linux-pc`, `-std=c++17`, exceptions enabled; intentionally depends on `long long` differing from `int`.
- Important symbols: many vector aliases (`FourShorts`, `TwoInts`, `FourFloats`, etc.), `Condition()`, `Operands()`, `ResultTypes()`, dependent-template helpers, `FourShortsVS`.
- Dependencies/integration: targets type checking of vector conditionals, scalar-to-vector promotion rules, enum rejection, result-type computation, template instantiation diagnostics, and the distinction between extended vectors and GCC vector types.
- Risks: diagnostics are very type-spelling-specific and depend on element count/size reasoning. This is tooling- and ABI-adjacent because vector type compatibility affects codegen paths.
- Study notes: `ResultTypes()` provides the clearest summary of Clang’s chosen typing rules; `mix_vector_types()` documents the non-interoperability boundary between `ext_vector_type` and `vector_size`.
