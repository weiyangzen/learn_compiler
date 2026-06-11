# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-explicit-object-parameters.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-explicit-object-parameters.cpp`
Tests C++23 explicit object parameters on Windows MSVC mangling/codegen, covering public/private/protected methods, `this auto`, `this auto&`, and explicit `this S` overloads, plus chaining through a by-value return in `chain_test`. The main symbols are `S` and `S2/T`; risk is incorrect mangling/access-encoding or wrong value/reference ABI for the explicit object parameter.
