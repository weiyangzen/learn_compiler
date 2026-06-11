# Research: sources/llvm-project/clang/test/Analysis/CFNumber.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/Analysis/CFNumber.c`
Analyzer test for `osx.coreFoundation.CFNumber` plus retain-count tracking. It checks width-mismatch diagnostics in both `CFNumberCreate` and `CFNumberGetValue`, plus ownership behavior influenced by `cf_returns_retained` / `cf_returns_not_retained`; this is about API-model correctness for CoreFoundation numeric boxing.
