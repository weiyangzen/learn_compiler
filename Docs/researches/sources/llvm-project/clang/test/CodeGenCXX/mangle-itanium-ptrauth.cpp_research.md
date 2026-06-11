# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-itanium-ptrauth.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-itanium-ptrauth.cpp`
- Purpose: checks Itanium mangling and emitted IR for pointer-authenticated types and member function pointers.
- Important symbols/config: `test_substitution::S::f`, `s_func funcs[]`, non-template `foo(int * __ptrauth(... ) *)`, templated `foo<T>`.
- Dependencies/integration: arm64 iOS and aarch64 Linux with `-fptrauth-intrinsics -fptrauth-calls`; also ABI compat 4 run.
- Risks/study notes: target-feature ABI test; especially important that ptrauth discriminator on member function pointers is stable.
