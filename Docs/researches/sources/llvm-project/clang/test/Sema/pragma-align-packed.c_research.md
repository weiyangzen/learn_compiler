# Research: sources/llvm-project/clang/test/Sema/pragma-align-packed.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-align-packed.c`
- Purpose: verifies interactions among `#pragma pack`, `#pragma options align=packed`, and explicit `aligned` fields.
- Key symbols: structs `s0`..`s3_1`, size assertions.
- Integration/risk/study: ABI/layout behavior under mixed packing directives; explicit field alignment may or may not dominate overall packing depending on form.
