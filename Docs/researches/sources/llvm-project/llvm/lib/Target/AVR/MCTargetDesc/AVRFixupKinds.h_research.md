# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRFixupKinds.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRFixupKinds.h`
Purpose: enumerates all AVR-specific fixup kinds and documents their semantic meaning.
Important symbols/configuration: `enum Fixups` from `fixup_32` through `fixup_port5`; `NumTargetFixupKinds`; `fixups::adjustBranchTarget()` right-shifts branch targets by one.
Dependencies: `MCFixup`.
Integration role: shared contract across assembler parser, MC expression handling, code emitter, asm backend, and ELF writer.
Risks: explicit note that order must match `Infos[]` in `AVRAsmBackend.cpp`; mismatch causes silent mis-encoding.
Study notes: this is the canonical fixup taxonomy for AVR.
