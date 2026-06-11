# Research: sources/llvm-project/clang/test/CodeGenCXX/implicit-exception-spec.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/implicit-exception-spec.cpp`
- Purpose: verifies implicit exception specifications on synthesized constructors for a class hierarchy become `nounwind` when suboperations are non-throwing.
- Important symbols/config: `A` with declared ctor/copy/move, `B : virtual A`, abstract `f`, `C : B`; globals `c1`, `c2(c1)`, `c3(static_cast<C&&>(c1))`.
- Dependencies/integration: x86_64 Linux with exceptions enabled; checks `B` constructors in IR have a shared `nounwind` attribute.
- Risks/study notes: attribute-propagation regression test with direct ABI/runtime implications for EH.
