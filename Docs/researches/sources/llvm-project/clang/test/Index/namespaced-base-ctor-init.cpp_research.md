# Research: sources/llvm-project/clang/test/Index/namespaced-base-ctor-init.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/namespaced-base-ctor-init.cpp`
Small regression for qualified base-constructor mem-initializers. `Derived() : ns1::Base() {}` should emit both `NamespaceRef=ns1` and `TypeRef=struct ns1::Base`. Integration role is constructor-initializer reference accuracy for qualified base names.
