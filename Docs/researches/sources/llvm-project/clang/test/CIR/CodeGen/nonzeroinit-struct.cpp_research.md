# Research: sources/llvm-project/clang/test/CIR/CodeGen/nonzeroinit-struct.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/nonzeroinit-struct.cpp`
Purpose: tests lowering of non-zero-initializable member-pointer/data-member-pointer fields from high-level CIR types into concrete ABI storage.  
Important symbols/configuration: `WithMemPtr`, `Trivial`, globals/local constants, and `-mmlir --mlir-print-ir-before=cir-cxxabi-lowering`; pre-lowering uses `!cir.method` / `!cir.data_member`, post-lowering rewrites them to integer/record storage (`!s64i`, `{i64,i64}`).  
Dependencies/integration role: important ABI-lowering test for C++ member pointer representations in globals and local constant copies.  
Risks/study notes: zero initialization is subtle: method pointers can be zero-initialized, but data-member null uses `-1`; the before/after phase split is the core study point.
