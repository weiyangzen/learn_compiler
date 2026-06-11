# Research: sources/llvm-project/clang/test/CIR/CodeGen/temporary-materialization-adjust.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/temporary-materialization-adjust.cpp`
Purpose: tests reference binding to subobjects of temporaries when adjustment is required: direct field access, pointer-to-member access, and derived-to-base conversion. Important symbols are `Base`, `Derived`, and functions `Field`, `MemPtr`, `DerivedToBase`; CIR checks focus on `ref.tmp0`, `cir.get_member`, `cir.ptr_stride`, and `cir.base_class_addr`. Dependencies: C++98 mode and CIR/LLVM comparisons. Integration role: it validates that CIR materializes the full temporary object and stores the adjusted subobject address into the bound reference. Risk/study note: pointer arithmetic and base adjustment are ABI-sensitive; this is a good file to study when debugging reference lifetime plus address-adjustment interactions.
