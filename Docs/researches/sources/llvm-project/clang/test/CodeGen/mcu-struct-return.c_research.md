# Research: sources/llvm-project/clang/test/CodeGen/mcu-struct-return.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mcu-struct-return.c`
Purpose: validates return ABI rules for empty/small/large structs and unions on `elfiamcu`. Key symbols/config: empty `U1`/`S1`, large `U2` via `sret`, small `U3`/`S2` in registers, and caller-side allocas/calls in `run`; integration role is target ABI coverage for aggregate returns; study note is zero-sized aggregates become `void`, while large aggregates switch to hidden sret pointers.
