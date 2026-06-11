# Research: sources/llvm-project/llvm/lib/CodeGen/TargetRegisterInfo.cpp

Source group: `group-006315-9ce411b9558b`
Grouped report: `Docs/researches/groups/group-006315-9ce411b9558b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetRegisterInfo.cpp`
- Purpose: implements target-independent pieces of `TargetRegisterInfo`, including register-class reasoning, allocatable-set construction, printing helpers, hint handling, and various subregister/register-allocation utilities.
- Important symbols/configuration:
  - `HugeSizeForSplit`: hidden threshold used by `shouldRegionSplitForVirtReg` to avoid expensive global splitting for huge trivially rematerializable live ranges.
  - Printing helpers: `printReg`, `printRegUnit`, `printVRegOrUnit`, `printRegClassOrBank`, `dumpReg`.
  - Register-class queries: `getAllocatableClass`, `getMinimalPhysRegClass`, `getCommonMinimalPhysRegClass`, `getCommonSubClass`, `getMatchingSuperRegClass`, `getCommonSuperRegClass`, `findCommonRegClass`.
  - Allocation support: `getAllocatableSet`, `getRegAllocationHints`, `isCalleeSavedPhysReg`.
  - Subregister/lane utilities: `getCoveringSubRegIndexes`, `checkSubRegInterference`, `getSubRegIdxSize`, `getSubRegIdxOffset`.
  - Copy-chain walkers: `lookThruCopyLike`, `lookThruSingleUseCopyChain`.
  - Debug expression helpers: `getOffsetOpcodes`, `prependOffsetExpression`.
- Dependencies:
  - Uses `MachineFunction`, `MachineRegisterInfo`, `MachineFrameInfo`, `LiveInterval`, `VirtRegMap`, `LiveRegMatrix`, `TargetInstrInfo`, `DIExpression`, and register metadata tables from generated target descriptions.
- Integration role:
  - Supplies shared backend logic for register allocators, spill/reload heuristics, copy coalescing, debug location materialization, and MIR diagnostics/printing.
  - Many target backends inherit these defaults and only override the target-specific edge cases.
- Risks:
  - Some algorithms assume generated register-class/subregister metadata is internally consistent; malformed target descriptions will trip asserts or give poor allocation behavior.
  - `checkAllSuperRegsMarked` and subreg covering logic are compile-time safeguards, but only in debugging/assert builds.
  - Mixed physical/virtual register interference is explicitly unsupported and will `llvm_unreachable`.
- Study notes:
  - Separate the file into four themes: diagnostics/printing, register-class lattice queries, allocator helpers, and debug-info expression helpers.
  - The templated minimal/common physreg-class helpers are key to understanding how LLVM infers class information for physical registers when the IR/MIR type is partial or absent.
