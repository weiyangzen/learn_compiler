# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-abi-examples.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-abi-examples.cpp`
- Purpose: checks IR names against canonical Itanium ABI example patterns for nested local classes, vtables, and member functions.
- Important symbols/config: `A::foo(int)` with local `B`, free `foo()` with local `C::D`, nested local `E::baz`.
- Dependencies/integration: Itanium ABI mangling only.
- Risks/study notes: reference-style ABI conformance test.
