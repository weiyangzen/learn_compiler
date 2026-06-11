# Research: sources/llvm-project/clang/test/CIR/CodeGen/struct-init.cpp

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/struct-init.cpp`
Purpose: covers aggregate and record initialization in both global and local contexts, including bitfields, partial init, default member init, designated/defaulted C++ members, bool fields, and expression-based aggregate construction. Important symbols include `BitfieldStruct`, `S`, `StructWithDefaultInit`, `StructWithFieldInitFromConst`, `StructWithBoolField`, plus functions `init`, `init_var`, `init_expr`, and `cxx_default_init_with_struct_field`; CIR checks focus on `#cir.const_record`, `cir.copy`, `cir.get_member`, and scalar stores. Dependencies: `x86_64-unknown-linux-gnu`, `-fclangir`, and cross-checks against CIR-lowered LLVM and classic LLVM. Integration role: it exercises the split between constant aggregate materialization (copy from hidden globals) and dynamic field-by-field emission. Risks/study notes: there are intentional behavioral differences documented against OGCG, especially zeroing of omitted fields and bitfield packing; those comments mark known CIR gaps and are valuable when debugging initializer lowering.
