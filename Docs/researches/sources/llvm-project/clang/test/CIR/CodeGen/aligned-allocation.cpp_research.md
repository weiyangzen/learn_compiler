# Research: sources/llvm-project/clang/test/CIR/CodeGen/aligned-allocation.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/aligned-allocation.cpp`
- Purpose: regression test for C++17 over-aligned `new`/`delete` in CIR and LLVM lowering.
- Key symbols: `struct alignas(32) Big { char data[80]; }`, `f()`, calls to `_ZnwmSt11align_val_t` and `_ZdlPvmSt11align_val_t`.
- Configuration: runs `clang_cc1` with `-std=c++17`, `-fclangir`, and checks both CIR and LLVM against classic LLVM codegen.
- Integration role: validates that object size is rounded to `96` and alignment `32` is threaded through allocation and sized/aligned delete.
- Risks/study notes: this is ABI-sensitive; mismatching padded size, chosen operator overload, or omission of alignment metadata would break parity with Itanium C++ runtime expectations.
