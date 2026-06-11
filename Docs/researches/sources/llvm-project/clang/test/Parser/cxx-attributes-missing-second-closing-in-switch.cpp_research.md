# Research: sources/llvm-project/clang/test/Parser/cxx-attributes-missing-second-closing-in-switch.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-attributes-missing-second-closing-in-switch.cpp`
- Purpose: switch-statement recovery when only one closing bracket is present in `[[fallthrough];;`.
- Key items: same shape as prior switch test but different malformed token stream.
- Role / risks / notes: ensures parser distinguishes first/second bracket loss and still reports a following bad statement cleanly.
