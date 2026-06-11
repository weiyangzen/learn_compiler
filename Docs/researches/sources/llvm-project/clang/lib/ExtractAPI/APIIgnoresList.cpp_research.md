# Research: sources/llvm-project/clang/lib/ExtractAPI/APIIgnoresList.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/ExtractAPI/APIIgnoresList.cpp`
Loads one or more ignore files into an `APIIgnoresList`, trimming lines, sorting symbol names, and serving membership checks through `lower_bound`; it also defines the custom `IgnoresFileNotFound` error. Dependencies are `FileManager`, LLVM `Expected/Error`, and basic algorithms; integration role is filtering symbols during symbol-graph serialization. Risks/study notes: parsing is intentionally simple, with no visible comment syntax or dedup pass, so malformed or duplicate lines are largely preserved after trim/sort.
