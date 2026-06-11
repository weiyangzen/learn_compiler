# Research: sources/llvm-project/clang/test/CodeGenCXX/empty-union.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/empty-union.cpp`

- Purpose: smoke test that empty unions, including one with a non-trivial destructor declaration, compile to LLVM IR without crashing.
- Important symbols/config: `union sigval {}`, `union NonPODUnion { ~NonPODUnion(); }`.
- Dependencies/integration: touches record layout and global emission for empty unions.
- Risks/study notes: no `FileCheck`; success is “emit IR at all”. This is mostly a crash/regression guard.
