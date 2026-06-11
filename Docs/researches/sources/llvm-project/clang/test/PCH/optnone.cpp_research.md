# Research: sources/llvm-project/clang/test/PCH/optnone.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/optnone.cpp`
Purpose: smoke-test that an `__attribute__((optnone))` function in a header can be serialized into PCH and later included while emitting LLVM. The only symbol is `foo()` gated out of `MAIN`. Integration role is attribute persistence; failure would usually show up as codegen crashes or missing IR attributes.
