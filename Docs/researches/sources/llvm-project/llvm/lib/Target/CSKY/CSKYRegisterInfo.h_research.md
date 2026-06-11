# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYRegisterInfo.h`
- Purpose: declaration of the target register-info implementation.
- Important symbols/configuration: overrides scavenging requirements, reserved-reg queries, frame-register selection, callee-save lists, and FI elimination.
- Dependencies: inherits generated `CSKYGenRegisterInfo`.
- Integration role: defines the interface contract that the codegen pipeline uses for register allocation and stack slot materialization.
- Risks: the header advertises that register scavenging and FI scavenging are always required; this backend expects those generic services to be available.
- Study notes: use this as the quick checklist of register-info hooks the backend customizes.
