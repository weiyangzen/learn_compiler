# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankSelect.cpp

Source group: `group-006441-dd2b71ad352d`
Grouped report: `Docs/researches/groups/group-006441-dd2b71ad352d_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPURegBankSelect.cpp`
Implements the `AMDGPURegBankSelect` `MachineFunctionPass`, which assigns initial register banks to generic virtual registers before the legalization rules above refine or repair those choices. The selection policy is simple: uniform values and some lane masks prefer SGPR, divergent `s1` values use `VCC`, and other divergent values use VGPR.

Important symbols and logic:
- `AMDGPURegBankSelect`: registered pass with required analyses `TargetPassConfig`, `GISelCSEAnalysisWrapperPass`, and `MachineUniformityAnalysisPass`; sets the `RegBankSelected` property.
- `RegBankSelectHelper`:
  - `isTemporalDivergenceCopy`: treats a `COPY` with implicit `$exec` use as a special case that should not be considered uniform-bankable.
  - `getRegBankToAssign`: central SGPR/VGPR/VCC choice.
  - `reAssignRegBankOnDef`: when a preselected instruction already gave a def a register class, rewrites the generic def to a banked vreg and inserts a `COPY` back.
  - `constrainRegBankUse`: inserts a `COPY` to convert a preselected producer’s register-class result into the bank expected by a generic consumer.
- `getVReg`: filters to virtual register operands only.
- `runOnMachineFunction`: walks every instruction, handles `COPY` specially, assigns banks to all generic defs, and inserts copies at class/bank boundaries while keeping CSE observers active.

Dependencies visible here:
- Uses `IntrinsicLaneMaskAnalyzer`, `MachineUniformityInfo`, `SIRegisterInfo`, and register-bank info from `GCNSubtarget`.
- Uses `CSEMIRBuilder` plus GISel observers so inserted copies participate in CSE bookkeeping.

Integration role:
- This is the first bank assignment pass in the AMDGPU GlobalISel pipeline. It intentionally does not solve opcode-specific legality; it establishes a consistent SGPR/VGPR/VCC baseline so `AMDGPURegBankLegalize` can later fix instructions that cannot actually be selected with those banks.

Risks and study notes:
- The temporal-divergence heuristic is narrowly encoded as “`COPY` with exactly one implicit operand equal to `$exec`”; if that shape changes, bank choice changes.
- The pass inserts compensating copies rather than deeply restructuring mixed generic/preselected interactions, so later combines are expected to clean up.
- Comments explicitly note a tricky uniform-`s1` case where the same logical value may need both SGPR and VCC-compatible forms; this file solves it by rewriting uses/defs, not by changing uniformity analysis itself.
