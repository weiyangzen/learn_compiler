# Research: sources/llvm-project/clang/test/CodeGenCXX/type_visibility.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type_visibility.cpp`
Purpose: verify how `visibility` and `type_visibility` map to emitted IR for member functions versus RTTI/vtable globals on Darwin, both default and `-fvisibility=hidden`. Key cases are `temp0`-`temp4` and `type0`-`type3`; `FUNS*` check function linkage while `VARS*` check `_ZTV*`, `_ZTI*`, `_ZTS*`. Integration role is CodeGen policy coverage for template instantiations and polymorphic classes; main risk is precedence confusion between entity visibility, type visibility, and TU defaults.
