# Research: sources/llvm-project/llvm/lib/IR/PrintPasses.cpp

Source group: `group-006352-19aa634f9542`
Grouped report: `Docs/researches/groups/group-006352-19aa634f9542_research.md`

## `sources/llvm-project/llvm/lib/IR/PrintPasses.cpp`
Purpose: hidden CLI plumbing for printing IR before/after passes and for changed-IR diff workflows. Important symbols/configuration: `-print-before`, `-print-after`, `-print-before-all`, `-print-after-all`, `-print-changed`, `-filter-passes`, `-filter-print-funcs`, temp-file helpers, and `doSystemDiff`.
Dependencies/integration: used by pass instrumentation / print pipelines, shells out to system `diff`, and temporarily disables the I/O sandbox for that call. Risks/study notes: filter-name sets are cached in static `unordered_set`s, and diff-mode behavior depends on external `diff` availability plus temp-file cleanup succeeding.
