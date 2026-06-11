# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-notail.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-notail.cpp`
- Purpose: checks `[[clang::not_tail_called]]` causes `notail` callsites when invoking annotated methods, including virtual dispatch.
- Important symbols/config: `foo1` exercises direct call (`m1`), virtual call through base (`m3`), reference-to-derived virtual override (`c.m4()`), and unannotated fallback (`m2`). The test explicitly checks one virtual call lacks `notail`, proving the attribute is not blanket-propagated.
- Dependencies/integration: callsite attribute selection depends on declaration selected by overload/virtual dispatch context.
- Risks: only callsite IR is checked, not callee function attributes. Useful contrast with `disable_tail_calls`, which is callee-side.
