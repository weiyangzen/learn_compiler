# Research: sources/llvm-project/clang/include/clang/Basic/MSP430Target.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/MSP430Target.def`
- Generated X-macro database of MSP430 MCU names and optional hardware multiplier feature classification.
- Important content:
  - Default macro forms: `MSP430_MCU(NAME)` and `MSP430_MCU_FEAT(NAME, HWMULT)`.
  - Devices are grouped into plain MCUs, `16bit` multiplier MCUs, `32bit` multiplier MCUs, and a generic target `msp430i2xxgeneric`.
- Dependencies/configuration:
  - Generated from TI `devices.csv` by `Target/MSP430/gen-msp430-def.py`; comments explicitly say not to edit by hand.
- Integration role:
  - Lets target parsing / feature setup instantiate device-name tables or switch logic from a single source of truth.
- Risks:
  - Data-only file; risks are mostly generation drift or local manual edits getting out of sync with the generator.
- Study notes:
  - Consumers will define the macros differently to emit enums, lookup tables, or feature maps.
