# Research: sources/llvm-project/clang/test/Index/complete-qualified.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-qualified.cpp`
Purpose: simple qualified completion test inside `Foo::` where `Foo` contains a templated member `C<Foo, class Bar> c`. Integration: it checks that class members and synthesized special members/destructor are surfaced in qualified context.
