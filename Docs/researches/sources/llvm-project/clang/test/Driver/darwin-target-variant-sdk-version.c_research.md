# Research: sources/llvm-project/clang/test/Driver/darwin-target-variant-sdk-version.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-target-variant-sdk-version.c`
Purpose: tests SDK version emission for both primary Darwin target and `-darwin-target-variant`, including swapped primary/variant roles. Important outputs are paired `-target-sdk-version` and `-darwin-target-variant-sdk-version`. Role: zippered build metadata contract. Risk: version attribution to the wrong side.
