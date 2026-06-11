# Research: sources/llvm-project/clang/test/Parser/cxx0x-override-control-keywords.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx0x-override-control-keywords.cpp`
- Purpose: verifies `final` and `override` remain contextual, usable as identifiers/member names where appropriate.
- Key items: `Base`, `S`, `T`, forward `struct override`, `Base2`, `A`.
- Role / risks / notes: no-diagnostics test for context-sensitive keyword handling.
