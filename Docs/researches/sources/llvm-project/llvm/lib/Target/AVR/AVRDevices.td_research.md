# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRDevices.td

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRDevices.td`
Purpose: exhaustive AVR subtarget feature taxonomy plus processor/device database.

Important symbols/configuration: defines reusable `SubtargetFeature`s for SRAM, jump/call forms, program-memory ops (`LPM`, `ELPM`, `SPM` variants), multiplication, tiny encoding, low-byte-first writes, memory-mapped registers, and ELF arch flags. `Family*` records compose features for architecture families; `Device` combines a name, family, ELF arch, and optional extra features. The file enumerates generic architecture names and a very large MCU list, including newer “Additions from gcc 14”.

Dependencies/integration: this is the central source for subtarget feature bits consumed by instruction predicates, frame lowering, asm printer conditionals, and selector logic. ELF architecture values feed emitted object metadata.

Risks/study notes: several comments admit known modeling shortcuts/TODOs, especially around skip errata and SRAM-related instruction variants. Device coverage is broad but maintenance-heavy; wrong family/extra-feature assignments would miscompile by enabling/disabling opcodes or changing data-write ordering. `FeatureLowByteFirst` materially affects multi-byte store/I/O lowering elsewhere.
