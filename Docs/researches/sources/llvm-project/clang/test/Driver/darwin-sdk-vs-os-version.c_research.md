# Research: sources/llvm-project/clang/test/Driver/darwin-sdk-vs-os-version.c

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-sdk-vs-os-version.c`
Purpose: ensures inferred deployment version from SDK never exceeds system-derived target version for generic Darwin targets. Role: prevents overly new macOS triples from SDK name/metadata alone. Risk: host/system fallback logic is easy to misapply.
