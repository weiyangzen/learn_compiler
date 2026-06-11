# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx17.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx17.cpp`
Purpose: small MS C++17 test for structured bindings and inline generic lambdas. Structured bindings from `f()` force synthesized decomposition helpers (`$S1`, `$S2`, `$S4`), and `i1`/`i2` verify that two inline generic lambdas with the same shape still get distinct types and template call-operators. Integration role: checks newly synthesized implementation names, not just user-written declarations. Risk: collisions between repeated inline synthetic entities.
