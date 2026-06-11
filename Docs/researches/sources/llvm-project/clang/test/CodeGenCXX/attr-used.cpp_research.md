# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-used.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-used.cpp`
- Purpose: checks `__attribute__((used))` on C++ inline ctors/dtors, nested-class methods, and delayed-emission methods.
- Important symbols/config: `X0` ctor/dtor must be emitted; `X1::Nested::f` must be emitted despite being inline/nested; `X2::bar` being `used` should also force `foo` emission once its body is parsed.
- Dependencies/integration: front-end deferred emission queue and inline method handling.
- Risks: mostly emission-order/regression coverage, not semantic runtime behavior. Study note: `used` can pull in dependencies required by the referenced body, not just the annotated function itself.
