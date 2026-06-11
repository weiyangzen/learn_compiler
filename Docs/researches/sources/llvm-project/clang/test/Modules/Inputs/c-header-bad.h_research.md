# Research: sources/llvm-project/clang/test/Modules/Inputs/c-header-bad.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/c-header-bad.h`
Intentionally malformed C header with unmatched `}` and `extern "C" {`; used to test diagnostic recovery from bad C headers in C++ modular contexts. Risk/study: brokenness is required.
