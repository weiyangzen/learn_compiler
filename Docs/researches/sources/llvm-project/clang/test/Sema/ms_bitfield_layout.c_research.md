# Research: sources/llvm-project/clang/test/Sema/ms_bitfield_layout.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/ms_bitfield_layout.c`
- Purpose: record-layout golden test for Microsoft bitfield ABI, with and without `#pragma pack(1)`.
- Key symbols/config: structs/unions `A`..`I1`, `-fdump-record-layouts`, `FileCheck`, final `int x[...]` to force instantiation.
- Integration/risk/study: ABI-critical; this is closer to binary-layout verification than ordinary Sema. Any layout engine change will need synchronized `CHECK` updates.
