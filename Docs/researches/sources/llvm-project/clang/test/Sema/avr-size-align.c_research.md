# Research: sources/llvm-project/clang/test/Sema/avr-size-align.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/avr-size-align.c`
Purpose: ABI conformance assertions for AVR scalar sizes and alignments. The file consists entirely of `_Static_assert`s over `sizeof`, `_Alignof`, and `__alignof` for integer and floating types. Integration role: acts as a front-end ABI contract test with no diagnostics expected.
