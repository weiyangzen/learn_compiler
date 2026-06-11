# Research: sources/llvm-project/clang/test/CodeGenCXX/used-decl-visitor.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/used-decl-visitor.cpp`
This is a no-assert regression test for `UsedDeclVisitor`. A static `A a;` feeds a default argument in `B(int b = a.a)`, and `foo()` default-constructs `B`. No IR checks exist; the sole purpose is proving CodeGen/AST visitation tolerates this dependency chain.
