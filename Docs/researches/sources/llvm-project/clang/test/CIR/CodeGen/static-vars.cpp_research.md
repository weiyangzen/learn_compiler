# Research: sources/llvm-project/clang/test/CIR/CodeGen/static-vars.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/static-vars.cpp`
Purpose: C++ counterpart to static-var emission, adding template static data members and inline function statics with comdat linkage. Important symbols are `implicitly_instantiated<T>::member`, `explicitly_instantiated<T>::member`, mangled local statics like `_ZZ5func1vE1j`, and inline-static `_ZZ4testvE1c`. Integration role: this covers C++ linkage/comdat rules on top of the simpler C local-static cases. Risks/study notes: distinguishing `linkonce_odr` vs `weak_odr` for template statics and giving inline-function statics comdat linkage are the key ABI-sensitive pieces.
