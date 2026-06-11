# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMCallLowering.h

Source group: `group-006473-e853bb9e66f0`
Grouped report: `Docs/researches/groups/group-006473-e853bb9e66f0_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMCallLowering.h`
- Purpose: declaration of the ARM GlobalISel call-lowering class.
- Important symbols: `ARMCallLowering` derives from `CallLowering` and overrides `lowerReturn`, `lowerFormalArguments`, `lowerCall`, and `enableBigEndian`; private helper `lowerReturnVal` factors shared return ABI logic.
- Dependencies/config: thin interface over `ARMTargetLowering`, `MachineIRBuilder`, `MachineInstrBuilder`, and LLVM calling-convention infrastructure.
- Integration role: included by ARM GlobalISel setup code to register call lowering for the target.
- Risks/study notes: the header is small, but it signals that ARM’s call lowering is intentionally custom rather than table-only; most interesting behavior is in the `.cpp`.
