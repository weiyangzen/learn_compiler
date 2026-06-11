# Research: sources/llvm-project/clang/test/CIR/CodeGen/new-array-size-conv.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/new-array-size-conv.cpp`
- Purpose: verifies CIR handles pre-C++14 array-new size conversion itself when Sema does not implicitly convert to `size_t`.
- Important symbols/configuration: `t_new_signed_size(int)` for `new double[n]` and `t_new_signed_size_char(int)` for `new char[n]`; CIR uses explicit sign extension, integral casts, overflow ops, and `select` to produce all-ones on invalid size.
- Dependencies/integration: directly tied to allocation-size computation before calling array `operator new[]`.
- Risks/study notes: there are two code paths: multiplier != 1 uses overflow-aware multiply, while byte-sized elements can detect negatives via signed compare alone.
