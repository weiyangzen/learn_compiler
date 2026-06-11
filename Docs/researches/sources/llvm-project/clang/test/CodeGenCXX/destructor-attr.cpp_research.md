# Research: sources/llvm-project/clang/test/CodeGenCXX/destructor-attr.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/destructor-attr.cpp`
Purpose: checks `[[gnu::destructor]]`/`__attribute__((destructor))` registration, including template-dependent priorities. Important symbols are `Foo::foo`, `template_dependent_cxx`, and `template_dependent_nttp`; checks inspect `@llvm.global_dtors` priorities and emitted bodies. Integration role: attribute-to-global-registration lowering.
