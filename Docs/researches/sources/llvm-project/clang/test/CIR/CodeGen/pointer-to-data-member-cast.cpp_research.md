# Research: sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-data-member-cast.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/pointer-to-data-member-cast.cpp`
Purpose: tests lowering of C++ pointer-to-data-member casts before and after `cir-cxxabi-lowering`. Important symbols are `Base1`, `Base2`, `Derived`, `cir.derived_data_member`, `cir.base_data_member`, null sentinel `-1`, zero-offset fast paths, `member_ptr_to_bool`, and reinterpret-cast bitcopy. Integration role: it shows how abstract CIR member-pointer ops become concrete signed-offset arithmetic in CIR/LLVM while preserving null semantics. Risks/study notes: offset adjustments must be skipped for null and for zero-offset casts; these are classic ABI corner cases.
