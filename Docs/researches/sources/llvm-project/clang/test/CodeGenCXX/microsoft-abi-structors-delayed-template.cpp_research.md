# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-structors-delayed-template.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-structors-delayed-template.cpp`
Purpose: tiny regression for delayed template parsing where a template instantiation triggers emission of a class with an implicit constructor and vtable use. Important symbols are `vtable_referenced_from_template::ImplicitCtor`, `foo(T)`, `bar()`, and the check that stores the `ImplicitCtor` vftable. Integration role: protects deferred parsing + codegen interaction on Windows targets; risk is “emit too late / not at all” for vtable references introduced only through instantiation, and study is simply to note that `new ImplicitCtor` inside a template must still force vtable materialization.
