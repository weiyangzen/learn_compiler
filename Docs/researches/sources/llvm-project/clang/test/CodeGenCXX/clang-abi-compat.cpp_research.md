# Research: sources/llvm-project/clang/test/CodeGenCXX/clang-abi-compat.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/clang-abi-compat.cpp`
Lit/FileCheck matrix for `-fclang-abi-compat` across C++98/17/20, testing ABI-version-sensitive manglings for vector arguments, move-only parameter passing, template prefix substitution, NTTPs, expression-primary encodings, inline-variable lambdas, and substitution bugs. Important symbols are `clang39`, `clang5`, `clang12_*`, `expr_primary::*`, `observe_lambdas`, `test10`, and `test_substitution::foo1`; this file sits directly on Itanium mangler/codegen boundaries, so the main risk is silent ABI drift when old-ABI compatibility modes or newer standard rules change.
