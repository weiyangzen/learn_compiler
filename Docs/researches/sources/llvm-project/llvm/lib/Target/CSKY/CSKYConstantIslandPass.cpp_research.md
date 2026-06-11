# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantIslandPass.cpp

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYConstantIslandPass.cpp`
- Purpose: late `MachineFunctionPass` that rewrites CSKY constant-pool use into scattered `CONSTPOOL_ENTRY` “islands” and lengthens branches when PC-relative ranges are exceeded; core state is `BBInfo`, `WaterList`, `CPUsers`, `CPEntries`, and `ImmBranches`.
- Important flow: `runOnMachineFunction` does initial end-of-function placement, scans blocks in `initializeFunctionInfo`, then iterates fixed-point over `handleConstantPoolUser` and `fixupImmediateBr`; placement relies on “water” blocks (non-fallthrough points), `HighWaterMark` monotonic movement, block splitting via `splitBlockBeforeInstr`, and offset recomputation with `adjustBBOffsetsAfter`.
- Integration, risks, study notes: tightly coupled to `CSKYInstrInfo::getInstSizeInBytes`, `CSKYMachineFunctionInfo::isLRSpilled`, `MachineConstantPool`, and branch opcodes/ranges; notable risks are many TODOs for 16-bit branch support, hardcoded convergence cap of 30 iterations, conservative-but-manual offset accounting, and empty island blocks left behind by `removeDeadCPEMI`.
