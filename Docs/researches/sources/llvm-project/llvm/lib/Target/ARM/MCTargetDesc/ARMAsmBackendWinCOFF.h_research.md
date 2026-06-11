# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackendWinCOFF.h

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackendWinCOFF.h`
- Purpose: Windows COFF-specific ARM backend specialization.
- Important symbols: only custom behavior is `createObjectTargetWriter`, which returns `createARMWinCOFFObjectWriter()`.
- Dependencies: inherits `ARMAsmBackend`; uses COFF object-writer factory from target descriptors.
- Integration role: minimal adapter that reuses common ARM fixup/relaxation logic while selecting WinCOFF emission; hardwired little-endian.
- Risks/study notes: most COFF-specific semantic restrictions actually live in `ARMAsmBackend.cpp` fixup handling, not here, so this header is thin but still required for factory dispatch.
