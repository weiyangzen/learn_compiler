# Research: sources/llvm-project/clang/test/AST/ast-dump-using-enum.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-using-enum.cpp`
Purpose: checks C++20 `using enum` AST dumping, including introduced shadow declarations, both directly and through PCH. Important symbols are `Bob::Foo`, `UsingEnumDecl` for `using enum Bob::Foo;`, and implicit `UsingShadowDecl` nodes for `Foo_a` and `Foo_b`. Risk is small but this test is important because `using enum` introduces a distinct declaration kind plus synthesized shadows.
