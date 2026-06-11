# Research: sources/llvm-project/llvm/include/llvm/MC/MCObjectStreamer.h

Source group: `group-006221-b5227fef6892`
Grouped report: `Docs/researches/groups/group-006221-b5227fef6892_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCObjectStreamer.h`
- Purpose and key symbols: object-file-oriented `MCStreamer` implementation. It owns `MCAssembler`, fragment allocation/storage, pending conditional assignments, emits instructions/data/fixups/labels/CFI/CodeView/DWARF/addrsig, and requires the integrated assembler.
- Integration, risks, study notes: central glue between parsed/emitted MC directives and the backend object writer. The fragment APIs (`ensureHeadroom`, `appendContents`, `addFixup`, special fragments) imply strict append/fixup ordering; incorrect fragment management can misassociate fixups or break relaxation-sensitive instructions.
