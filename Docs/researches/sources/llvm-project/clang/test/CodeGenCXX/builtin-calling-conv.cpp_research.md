# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-calling-conv.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-calling-conv.cpp`
Verifies that builtin and standard function declarations get the correct target calling convention, independent of user default-calling-conv settings. `user()` calls `::operator new`, `__builtin_erff`, and `foo()`, and checks compare Linux, SPIR, and Win32 emission: SPIR adds `spir_func`, Windows applies `stdcall` only to user functions/operator new but not to the builtin `erff`. Integration role is ABI conformance for builtins and redeclarations; risk is accidental propagation of platform-default or user-forced calling conventions onto builtin decls.
