# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiInstrInfo.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiInstrInfo.cpp`
Purpose: MachineInstr-level target behavior after instruction selection: copies, stack-slot loads/stores, branch analysis/insertion/removal, compare/select optimization, memory disjointness, and target-flag serialization. Important symbols: `copyPhysReg`, `storeRegToStackSlot`, `loadRegFromStackSlot`, `areMemAccessesTriviallyDisjoint`, `analyzeCompare`, `optimizeCompareInstr`, `optimizeSelect`, `analyzeBranch`, `insertBranch`, `removeBranch`, and helpers like `flagSettingOpcodeVariant`. Dependencies/integration: relies on `LanaiCondCode`, generated opcodes, `LanaiRegisterInfo`, and `TargetInstrInfo` clients such as BranchFolder/IfConverter/PEI. Risks/study notes: compare optimization is conservative but subtle because it rewrites SR-producing instructions and may invert conditions; select optimization only folds single-use, movable, predicable defs; branch analysis only handles simple `BT`/`BRCC` shapes.
