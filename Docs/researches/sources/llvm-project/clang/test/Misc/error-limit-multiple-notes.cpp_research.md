# Research: sources/llvm-project/clang/test/Misc/error-limit-multiple-notes.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/error-limit-multiple-notes.cpp`
- Purpose/integration: verifies `-ferror-limit 1` still emits all notes attached to the first error, then stops before later errors.
- Risks/study notes: important policy distinction between suppressing subsequent errors and suppressing notes for the current one.
