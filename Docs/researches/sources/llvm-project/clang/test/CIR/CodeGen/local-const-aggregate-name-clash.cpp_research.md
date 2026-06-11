# Research: sources/llvm-project/clang/test/CIR/CodeGen/local-const-aggregate-name-clash.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/local-const-aggregate-name-clash.cpp`
- Purpose: guards against collisions in compiler-generated constant globals for same-named local aggregates in different blocks.
- Important symbols/configuration: function `f(bool)` has two local `arr` declarations of different sizes; CIR/LLVM/OGCG each must materialize two distinct backing globals.
- Dependencies/integration: covers constant-global naming used for memcpy-style array initialization.
- Risks/study notes: the failure mode would be reusing one `@__const.<func>.<var>`-style symbol for incompatible array types or values; this is a quiet but serious IR typing bug if broken.
