# Research: sources/llvm-project/clang/test/CodeGenCXX/constructor-attr.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-attr.cpp`
Verifies `__attribute__((constructor))` / `[[gnu::constructor(P)]]` create correct `@llvm.global_ctors` entries and preserve template-dependent priorities. Important symbols are `Foo::foo`, `template_dependent_cxx`, `template_dependent_gnu`, `f`, and `template_dependent_nttp`; the risk is dropping constructor attributes during template instantiation or mangling.
