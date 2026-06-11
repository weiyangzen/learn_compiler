# Research: sources/llvm-project/clang/test/Misc/include-stack-for-note-flag.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/include-stack-for-note-flag.cpp`
- Purpose/integration: tests `-fdiagnostics-show-note-include-stack` and its negation for notes caused by includes and macro expansions.
- Risks/study notes: output-policy regression; same semantic error should differ only in include-stack note presence.
