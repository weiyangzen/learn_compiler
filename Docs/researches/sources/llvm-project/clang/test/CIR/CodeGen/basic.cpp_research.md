# Research: sources/llvm-project/clang/test/CIR/CodeGen/basic.cpp

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/basic.cpp`
Purpose: C++ counterpart to `basic.c`, focused on enums with underlying types, locals/constness, references, pointer lifetimes, and simple namespace-less ABI mangling.

- Configuration: `-std=c++20`, CIR only, with diagnostics piped through `FileCheck`.
- Important symbols: enum globals `a/b/c/d`; functions `f1`..`f5`, `max_size`, `ref_arg`, `return_ref`, `ref_local`, global `gs`.
- Dependencies/integration: exercises CIR-only emission for C++ constructs: reference parameters as pointer-like values, returning references, scoped local lifetimes via `cir.scope`, and mangled names.
- Key behaviors: enum underlying signedness differs from the C file; reference variables are stored as pointer allocas marked `const`; returning a reference returns a pointer to the referred object; `f5` deliberately models a dangling pointer escape after a scoped local.
- Risks: `f5` encodes undefined behavior in source, so the test is only about IR shape, not correctness; CIR-only checks mean there is no LLVM/OGCG cross-check here.
- Study notes: this file is useful for understanding how CIR represents C++ references explicitly as pointers plus storage metadata.
