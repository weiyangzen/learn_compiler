# Research: sources/llvm-project/clang/test/CIR/CodeGen/no-unique-address.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/no-unique-address.cpp`
Purpose: tests record-lowering for `[[no_unique_address]]`, including tail-padding overlap and regression coverage for unions/final classes.  
Important symbols/configuration: `Middle`, `Outer`, `OuterUnion`, `OuterFinal`; CIR expects a base-subobject storage type (`!rec_Middle2Ebase`) and constructor copy with `skip_tail_padding`.  
Dependencies/integration role: this is a layout/ABI test for CIRRecordLowering and constructor emission, mirrored against LLVM struct layouts and memcpy size.  
Risks/study notes: the documented regression was a crash from unset base-subobject type for union/final records; overlap correctness and non-crashing storage-type selection are the main study points.
