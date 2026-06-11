# Research: sources/llvm-project/clang/test/PCH/pch-instantiate-templates-forward-decl.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-instantiate-templates-forward-decl.cpp`
Purpose: checks when template instantiation should happen relative to a forward declaration loaded from PCH. `g()` calls `f<X>()` before `X` is complete; `f<T>` later defines `T t;`, and only after `BODY` does `struct X {}` appear, so the incomplete-type error location proves instantiation timing. Integration role is deferred vs eager template instantiation under PCH.
