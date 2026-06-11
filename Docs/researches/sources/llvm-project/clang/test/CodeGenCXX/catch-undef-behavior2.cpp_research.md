# Research: sources/llvm-project/clang/test/CodeGenCXX/catch-undef-behavior2.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/catch-undef-behavior2.cpp`
- Purpose: focused UBSan regression ensuring optional-bool logic does not lower through a problematic `select`.
- Key pieces: `GetOptionalBool(bool*)` and `GetBool(bool)`.
- Integration / risks / study notes: tiny but useful to study how sanitizer-friendly control flow can constrain scalar lowering choices.
