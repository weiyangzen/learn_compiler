# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.h

Source group: `group-006478-364524b5365c`
Grouped report: `Docs/researches/groups/group-006478-364524b5365c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrInfo.h`
- Purpose: declares `ARMInstrInfo`, the ARM specialization of `ARMBaseInstrInfo`.
- Important symbols/configuration: owns an `ARMRegisterInfo RI`, exposes `getNop()`, `getUnindexedOpcode()`, `getRegisterInfo()`, and privately overrides `expandLoadStackGuard()`.
- Dependencies visible here: `ARMBaseInstrInfo.h` and `ARMRegisterInfo.h`; forward declaration of `ARMSubtarget`.
- Integration role: this is the public interface consumed by the rest of the ARM backend and generic codegen when it needs ARM instruction semantics plus register info from a single object.
- Risks and study notes: the interface is small, but it encodes an important construction pattern: `ARMInstrInfo` contains the register info object used by the base instruction-info layer. Read it together with the `.cpp`, since almost all behavior is implemented there.
