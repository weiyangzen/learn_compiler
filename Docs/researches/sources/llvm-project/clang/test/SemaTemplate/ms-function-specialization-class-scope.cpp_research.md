# Research: sources/llvm-project/clang/test/SemaTemplate/ms-function-specialization-class-scope.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/ms-function-specialization-class-scope.cpp`
Large MS extension suite for explicit specialization of member function templates inside class scope, including constructors and static/non-static context rules. Symbols include `A::f`, `B<T>::f`, `TemplateClass::specialized_member_template`, `UsesThis::A` / `D` / `E`, and many checks for `this`, member access, address-of-member, and objectless calls. Integration role is compatibility plus semantic correctness after specialization is attached; risk is extremely high because many diagnostics depend on whether the body is treated as static/non-static and on base lookup.
