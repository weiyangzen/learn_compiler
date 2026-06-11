# Research: sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional-with-wrapper.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cleanup-conditional-with-wrapper.cpp`
- Purpose: non-EH version of the wrapper/aggregate conditional cleanup scenarios.
- Important symbols/config: same visible actors as EH variant: `Wrapper`, `APInt`, `APFixedPoint`, `Path`, `Iter`, `Entry`.
- Dependencies/integration: checks `cleanup normal` rather than `cleanup all`, with simpler CFG and plain calls instead of invokes/landingpads.
- Risks/study notes: useful paired reading with the EH file to isolate what changes solely because exceptions are enabled.
