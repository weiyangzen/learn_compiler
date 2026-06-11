# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackendDarwin.h

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackendDarwin.h`
- Purpose: Darwin-specific ARM backend wrapper around `ARMAsmBackend`.
- Important symbols: stores `MCRegisterInfo &MRI`, `Triple TT`, and `Subtype`; `createObjectTargetWriter` selects Mach-O ARM object writer; `generateCompactUnwindEncoding` is overridden for Darwin compact unwind generation.
- Dependencies: `MachO::getCPUType/getCPUSubType`, `MCObjectWriter`, `MCContext`, and the generic ARM backend.
- Integration role: binds assembler backend behavior to Mach-O output and compact-unwind metadata generation; always uses little-endian ARM.
- Risks/study notes: subtype is derived with `cantFail`, so invalid triples would be fatal; the compact-unwind implementation in the `.cpp` only emits nonzero encodings for armv7k and otherwise falls back to DWARF-or-none behavior.
