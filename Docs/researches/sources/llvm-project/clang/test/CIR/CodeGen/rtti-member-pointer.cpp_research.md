# Research: sources/llvm-project/clang/test/CIR/CodeGen/rtti-member-pointer.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/rtti-member-pointer.cpp`
Purpose: tests RTTI emission for thrown data-member pointers and member-function pointers. Important symbols are mangled RTTI globals `_ZTS*`, `_ZTI*`, `_ZTIM*`, use of `__class_type_info`, `__pointer_to_member_type_info`, `__function_type_info`, and `cir.throw` referencing the proper typeinfo symbol. Integration role: this validates CIR’s ABI object model for exception throwing of member-pointer types. Risks/study notes: member-data and member-function pointer RTTI have different pointee-type structure; using the wrong vtable/typeinfo node would break EH matching.
