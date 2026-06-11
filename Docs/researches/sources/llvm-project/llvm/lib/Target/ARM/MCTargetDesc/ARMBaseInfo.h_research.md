# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMBaseInfo.h

Source group: `group-006488-1644c502fdcb`
Grouped report: `Docs/researches/groups/group-006488-1644c502fdcb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMBaseInfo.h`
- Purpose: shared ARM MC-layer constants/helpers for operand decoding, addressing modes, barrier options, instruction flags, and target operand flags.
- Important symbols: `ARM_PROC`, `ARM_MB`, `ARM_TSB`, and `ARM_ISB` stringify instruction-encoded option fields; `isARMLowRegister` tests `r0-r7`; `ARMII::AddrMode`, `IndexMode`, `TOF`, and the large instruction-flag enum define encoding metadata used across assembler, printer, and codegen tables.
- Dependencies: includes generated/descriptor-level `ARMMCTargetDesc.h`, `Utils/ARMBaseInfo.h`, and `llvm_unreachable`.
- Integration role: provides stable enums and bit layouts shared by TableGen-generated instruction descriptions and MC consumers; many printer/backend helpers depend on these exact encodings.
- Risks/study notes: several enums directly encode ABI or instruction-bit meanings, so renumbering is dangerous; the flag namespace mixes operand flags, form bits, domain bits, and bitfield shifts in one header, so readers need to separate semantic layers carefully.
