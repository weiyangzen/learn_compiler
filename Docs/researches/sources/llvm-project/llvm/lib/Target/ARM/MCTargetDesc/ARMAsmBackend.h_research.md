# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackend.h

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAsmBackend.h`
- Purpose: declares the shared ARM assembler backend API used by format-specific subclasses.
- Important symbols: `hasNOP` gates true architectural NOP encodings on `ARM::HasV6T2Ops`; public methods expose fixup lookup/info, relocation forcing, fixup evaluation/application, instruction relaxation, relaxation diagnostics, NOP writing, and pointer size (`4` bytes).
- Dependencies: inherits `MCAsmBackend`; depends on ARM target enums from `ARMFixupKinds.h` and `ARMMCTargetDesc.h`, plus `MCSubtargetInfo`.
- Integration role: base class for Darwin/ELF/WinCOFF backends; centralizes format-independent ARM/Thumb encoding policy while subclasses mainly supply object writers and optional relocation-name lookup overrides.
- Risks/study notes: constructor ignores `Target &T` and only forwards endianness to `MCAsmBackend`; `shouldForceRelocation` is non-`const`, so callers must use the concrete backend instance rather than generic const access patterns.
