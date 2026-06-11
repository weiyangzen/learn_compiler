# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-rtti.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-rtti.cpp`
- Purpose: MSVC-specific check for RTTI-related offset metadata used by CFI-vcall.
- Key pieces: `A` with out-of-line constructor; RUN lines compare normal RTTI data and `-fno-rtti-data`.
- Integration / risks / study notes: verifies metadata offset changes from nonzero to zero when RTTI data is suppressed; tightly tied to MS ABI representation.
