# Research: sources/llvm-project/clang/test/CodeGenCXX/union-dtor.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/union-dtor.cpp`
This regression test ensures user-defined union/anonymous-union destructors do not emit calls to inactive variant-member ctors/dtors. `FooBar` and `Variant` contain impossible-to-instantiate `Foo<>` and real `Bar`, and the FileCheck asserts those member ctor/dtor names never appear. Risk is variant-member lifetime code accidentally synthesized for unions.
