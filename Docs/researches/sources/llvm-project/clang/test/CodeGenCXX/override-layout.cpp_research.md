# Research: sources/llvm-project/clang/test/CodeGenCXX/override-layout.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/override-layout.cpp`
Purpose: round-trip test for dumping layouts and feeding them back via `-foverride-record-layout`, expecting identical results. Important symbols: `X0`-`X8`, macros `PACKED`/`ALIGNED16`, empty bases, virtual inheritance, bit-fields, anonymous unions, and aligned virtual classes. Dependencies/integration: multiple runs generate `%t.layouts`, diff pre/post override output, and check C++17-specific emission. Risks/study notes: this is the broadest override-layout regression and a good study entry point for serialization fidelity.
