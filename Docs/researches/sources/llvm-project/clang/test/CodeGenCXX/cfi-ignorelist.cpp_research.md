# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-ignorelist.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-ignorelist.cpp`
- Purpose: checks sanitizer ignorelist matching for `cfi-vcall` and umbrella `cfi` sections.
- Key pieces: `S1`, `std::S2`, `s1f`, `s2f`, and RUN lines that synthesize ignorelist files.
- Integration / risks / study notes: verifies type-pattern `std::*` suppresses checks only for the intended CFI categories; useful study note for ignorelist scoping behavior.
