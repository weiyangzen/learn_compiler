# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMFixupKinds.h

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMFixupKinds.h`
- Purpose: canonical enumeration of ARM target fixup kinds used by the assembler backend, object writers, and printers.
- Important symbols: fixups cover ARM/Thumb PC-relative loads, ADR, branches, BL/BLX, MOVW/MOVT, Thumb split-byte relocations, mod-imm/T2 immediates, and MVE/Branch-Future loop constructs (`fixup_bf_*`, `fixup_wls`, `fixup_le`).
- Dependencies: built on `MCFixup`’s `FirstTargetFixupKind`/`LastTargetFixupKind`.
- Integration role: ordering is ABI-critical because `ARMAsmBackend.cpp`’s `MCFixupKindInfo` tables assume exact enum order; relocation writers also pattern-match these values.
- Risks/study notes: comments distinguish similar-looking fixups by scaling, encoded-bit omissions, and Thumb halfword reordering; those distinctions drive the very different encoders in `adjustFixupValue`, so treating them as interchangeable would be incorrect.
