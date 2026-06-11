# Research: sources/llvm-project/clang/test/SemaCXX/ptrauth-incomplete-virtual-member-function-return-arg-type.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-incomplete-virtual-member-function-return-arg-type.cpp`
Tests pointer-auth-enabled semantic checks when taking addresses of virtual member functions whose return or parameter types are incomplete, across Apple and GNU AArch64 triples. Key symbols are `S::virtual0/1/2/3`, `S2<T>::virtual0`, and the address-of expressions that distinguish valid nonvirtual uses from invalid virtual uses. Integration role is Sema for ptrauth call signing metadata on member-function pointers; main risk is delayed instantiation and different diagnostics between templated and non-templated virtual members.
