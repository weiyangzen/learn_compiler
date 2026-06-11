# Research: sources/llvm-project/clang/test/CodeGenCXX/pfp-memcpy.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pfp-memcpy.cpp`
Purpose: checks that trivial assignment/copy-construction of PFP-bearing classes uses raw `memcpy` plus explicit protected-field reload/store fixups. Important symbols: `ClassWithTrivialCopy`, `trivial_assign`, `trivial_copy`, and synthesized copy ctor. Dependencies/integration: experimental PFP ABI/tagging. Risks/study notes: demonstrates that bytewise copy alone is insufficient once field protection depends on object address.
