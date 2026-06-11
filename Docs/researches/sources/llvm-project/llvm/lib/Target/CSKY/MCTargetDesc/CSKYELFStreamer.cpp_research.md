# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYELFStreamer.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYELFStreamer.cpp`
- Purpose: emits CSKY ELF-specific attributes, mapping symbols, and ELF header flags.
- Important symbols/configuration: `CSKYTargetELFStreamer` constructor sets `e_flags`; `finishAttributeSection` builds `.csky.attributes`; `emitTargetAttributes` derives ISA/FPU/DSP attribute values from feature bits; `CSKYELFStreamer::EmitMappingSymbol` emits `$t`/`$d`.
- Dependencies: ELF constants, `CSKYAsmBackend`, `CSKYBaseInfo`, `CSKYTargetParser`, `CSKYAttributes.h`, and `MCELFStreamer`.
- Integration role: this is where subtarget features become ELF metadata. It also guarantees mapping symbols switch between text/data emissions for consumers that care about mixed-content sections.
- Risks: feature-to-attribute translation is manual and extensive; new feature bits must be mirrored here or emitted binaries will advertise incorrect capabilities. Processor selection falls back to `EF_CSKY_810` in the default path.
- Study notes: `emitTargetAttributes` is the best compact summary of which architectural features the backend considers externally visible at the ELF level.
