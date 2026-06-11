# Research: sources/llvm-project/clang/test/CodeGen/aapcs-align.cpp

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/aapcs-align.cpp`
Purpose: AAPCS32 ABI test for alignment-driven aggregate passing, including packed/over-aligned structs and oversized bitfields. Important symbols/config: `S`, `S8`, `S16`, `SF8`, `SF16`, `P`, `P8`, `OverSizedBitfield`, `VeryOverSizedBitfield`, globals recording `sizeof/alignof`, and call sites `g0`-`g8`. Dependencies/integration: ARM target `cortex-a8`; checks whether structs are lowered as arrays of ints/i64 or indirect byval, with natural alignment capped at 8. Risks/study notes: strong study file for how AAPCS32 uses containerized array types to encode aligned aggregates in IR.
