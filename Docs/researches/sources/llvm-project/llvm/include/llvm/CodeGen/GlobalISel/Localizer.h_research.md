# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Localizer.h

Source group: `group-006172-3f4f8428603e`
Grouped report: `Docs/researches/groups/group-006172-3f4f8428603e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/Localizer.h`
- Purpose: declares a pass that moves or duplicates constant-like machine instructions closer to uses to reduce live ranges and help the fast register allocator.
- Important symbols: `Localizer` pass, `DoNotRunPass`, `MRI`, `TTI`, `LocalizedSetVecT`, `isLocalUse`, `getNumPhiUses`, `localizeInterBlock`, and `localizeIntraBlock`.
- Dependencies: `MachineFunctionPass`, `MachineRegisterInfo`, `MachineInstr`, `MachineOperand`, `MachineBasicBlock`, and `TargetTransformInfo`. `TTI` suggests rematerialization cost influences whether localization is worthwhile.
- Integration role: operates on GlobalISel-style MIR after constants have been materialized too early, especially in the entry block. It treats PHI uses specially by considering them as uses in predecessor blocks.
- Risks: duplication improves live ranges but can increase instruction count. The “one instance per basic block” policy balances reuse against code growth, but still depends on accurate local-use classification and PHI accounting.
- Study notes: this header is small but conceptually important: it documents a deliberate workaround for fast-regalloc limitations, not a generic CSE/remat framework. Track inter-block cloning first, then intra-block tightening.
