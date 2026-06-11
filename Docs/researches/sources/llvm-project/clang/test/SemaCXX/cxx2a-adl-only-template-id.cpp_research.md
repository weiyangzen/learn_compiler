# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-adl-only-template-id.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-adl-only-template-id.cpp`
Purpose: exercises ADL-only template-id parsing and the ambiguity between template-id syntax and relational/comma expressions. Important symbols are namespace `N` overloads, calls like `f<int>(q)`, typo-correction examples, and invalid uses that force parser recovery. Integration role is parser+name-lookup coverage; study notes are that several diagnostics intentionally validate the chosen parse, not just lookup success.
