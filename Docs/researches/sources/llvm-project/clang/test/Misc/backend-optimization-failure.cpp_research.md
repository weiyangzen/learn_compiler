# Research: sources/llvm-project/clang/test/Misc/backend-optimization-failure.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/backend-optimization-failure.cpp`
- Purpose/integration: same optimization-failure scenario as the nodbg variant, but with line-tables-only debug info enabled.
- Risks/study notes: compares diagnostic quality when debug metadata is present; useful for backend/frontend diagnostic handoff study.
