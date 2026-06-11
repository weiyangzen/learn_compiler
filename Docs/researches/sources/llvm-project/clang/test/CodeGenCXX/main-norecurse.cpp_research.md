# Research: sources/llvm-project/clang/test/CodeGenCXX/main-norecurse.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/main-norecurse.cpp`
- Purpose: checks `main` gets `norecurse` among its function attributes.
- Important symbols/config: trivial `main`.
- Dependencies/integration: emitted LLVM IR attributes only.
- Risks/study notes: optimizer-hint policy test, very small.
