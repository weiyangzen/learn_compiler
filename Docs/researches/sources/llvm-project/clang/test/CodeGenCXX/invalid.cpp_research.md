# Research: sources/llvm-project/clang/test/CodeGenCXX/invalid.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/invalid.cpp`
- Purpose: negative smoke test that invalid code does not proceed into crashing LLVM IR generation.
- Important symbols/config: incomplete `A` containing unknown `B y;`.
- Dependencies/integration: `not %clang_cc1 -g -emit-llvm`.
- Risks/study notes: only guards crash behavior; no semantic output beyond failure.
