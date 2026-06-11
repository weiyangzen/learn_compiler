# Research: sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/synthesized_body.cpp

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/synthesized_body.cpp`
- Purpose: relevant-lines mapping involving a synthesized library body (`std::call_once`-style template).
- Important symbols: fake `std::once_flag`, `std::call_once`, `deref`, `call_deref_once`.
- Integration/risk notes: ensures relevant-line tracking includes user code participating in synthesized-body analysis.
