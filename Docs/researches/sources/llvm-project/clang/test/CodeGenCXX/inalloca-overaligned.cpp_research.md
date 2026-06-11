# Research: sources/llvm-project/clang/test/CodeGenCXX/inalloca-overaligned.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inalloca-overaligned.cpp`
- Purpose: verifies MS ABI passing rules for overaligned, non-trivial, and `[[trivial_abi]]` types in ordinary and `inalloca` call paths.
- Important symbols/config: `NonTrivial`, `OverAligned`, `Both`, `MyPtr`; functions `receive_*` and `pass_*`.
- Dependencies/integration: i386 Win32 with MS extensions; checks when parameters are packed as pointers in `inalloca`, passed indirectly by pointer, or passed directly despite non-triviality due to `trivial_abi`.
- Risks/study notes: target ABI corner cases; good study material for interaction between alignment, triviality, and calling convention lowering.
