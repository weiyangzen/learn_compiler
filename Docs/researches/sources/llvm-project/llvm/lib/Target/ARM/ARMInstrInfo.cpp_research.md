# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.cpp

Source group: `group-006478-364524b5365c`
Grouped report: `Docs/researches/groups/group-006478-364524b5365c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.cpp`
- Purpose: implements a small but important subset of `ARMInstrInfo`: construction, NOP materialization, indexed-to-unindexed opcode mapping, and stack-guard load expansion.
- Important symbols/configuration: `ARMInstrInfo::getNop()`, `getUnindexedOpcode()`, and `expandLoadStackGuard()`. `getNop()` selects `ARM::HINT #0` when available, otherwise falls back to `ARM::MOVr R0, R0` with always predicate operands.
- Dependencies visible here: ARM opcode enums from `ARM.h`, `BuildMI`, `MachineMemOperand`, `Module` stack protector configuration, `ARMSubtarget`, `TargetMachine`, and ELF/PIC/TLS-related target hooks.
- Integration role: `expandLoadStackGuard()` is the main backend-specific lowering hook shown here. It chooses among TLS, literal-load, MOVW/MOVT-style, GOT, and indirect-symbol sequences based on module guard mode, subtarget capabilities, relocation model, and symbol locality.
- Risks: stack-guard expansion is target/OS/relocation sensitive. The visible branches distinguish TLS, non-DSO-local ELF, PIC vs non-PIC, `useMovt()`, and indirect-symbol cases; a mistake here can break stack protector correctness or relocatability.
- Study notes: the interesting path is `expandLoadStackGuard()`. Trace its decision tree first, then check how it preserves memory operands and attaches GOT-specific `MachineMemOperand` metadata.
