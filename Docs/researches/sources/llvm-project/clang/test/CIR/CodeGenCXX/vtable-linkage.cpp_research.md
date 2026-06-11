# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/vtable-linkage.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/vtable-linkage.cpp`
Purpose: large linkage/comdat matrix for emitted vtables, RTTI, VTTs, and type names across anonymous namespaces, key functions, explicit/implicit template instantiations, explicit specializations, and extern templates. Important symbols are `_ZTV*`, `_ZTI*`, `_ZTS*`, `_ZTT*` globals and classes/templates `A`–`I`; dependencies are Itanium key-function rules, linkage computation, COMDAT emission, and template instantiation state. Integration role: this is the primary CIR regression suite for deciding when RTTI/vtables are `external`, `internal`, `weak_odr`, or `linkonce_odr`; risk/study note: the tricky cases are extern templates and template classes whose key functions are declared but not instantiated in the current TU.
