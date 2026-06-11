# Research: sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/FunctionLoweringInfo.cpp

Source group: `group-006304-5b57a127eb04`
Grouped report: `Docs/researches/groups/group-006304-5b57a127eb04_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SelectionDAG/FunctionLoweringInfo.cpp`
Purpose: initializes and owns per-function lowering state shared by SelectionDAG and FastISel, especially IR-value-to-vreg mapping, stack object setup, EH block metadata, PHI placeholders, and lightweight value facts.

Important symbols/configuration:
- `FunctionLoweringInfo::set(...)` is the main initializer. It computes `CanLowerReturn`, scans the IR for allocas/calls/intrinsics, creates `MachineBasicBlock`s, allocates PHI result vregs, and maps EH metadata to machine blocks.
- `isUsedOutsideOfDefiningBlock`: decides which instruction results must be exported into `ValueMap`.
- `getPreferredExtendForValue`: heuristic for signed vs unsigned extension preference based on compare/call users; skipped at `-O0`.
- `StaticAllocaMap`: records static allocas folded into the frame layout.
- `InitializeRegForValue`, `CreateReg`, `CreateRegs`: allocate vregs, including multi-register aggregates/expanded values.
- `ComputePHILiveOutRegInfo`, `GetLiveOutRegInfo`: maintain conservative known-bits / sign-bit information for PHI destinations.
- EH helpers include `CatchObjects`, funclet personality handling, and `getCatchPadExceptionPointerVReg`.
- `clear()` resets all function-specific maps, including reg fixups and statepoint bookkeeping.

Dependencies:
- Depends on `SelectionDAG`, `TargetLowering`, `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, EH helpers (`WinEHFuncInfo`), `UniformityAnalysis`, and IR constructs like `AllocaInst`, `PHINode`, `IntrinsicInst`, `CallBase`.
- Uses target frame lowering for stack alignment/realignment and target lowering for return legality, varargs, inline asm constraints, and register classes.

Integration role:
- Provides the shared contract that FastISel and SelectionDAG rely on: `ValueMap`, `MBBMap`, static frame indices, PHI placeholders, return-lowering legality, and machine-level metadata flags.
- Pre-creates machine PHIs so later lowering only has to fill incoming operands.
- Captures function-wide properties that alter later codegen, such as `setHasVAStart`, `setHasFakeUses`, `setExposesReturnsTwice`, `setHasMustTailInVarArgFunc`, and opaque SP adjustments.

Risks:
- Static-vs-dynamic alloca decisions are target- and alignment-sensitive; mistakes affect frame layout and catch-object placement.
- `InitializeRegForValue` asserts `VirtReg2Value.empty()`, so reverse mapping is expected to be built lazily after normal initialization, not incrementally.
- `ComputePHILiveOutRegInfo` is conservative and explicitly weak on big-endian multi-register integers.
- EH pad filtering is delicate: some IR EH blocks are “imaginary” and must not get normal machine blocks/instructions.

Study notes:
- Start with `set()`; it explains most persistent lowering state in one pass.
- The distinction between `StaticAllocaMap` and variable-sized objects is central to later addressing/debug behavior.
- `ValueMap` is allocated only for values escaping their block; block-local FastISel caching is separate.
- The preferred-extend heuristic is a useful example of cross-user analysis performed before actual instruction selection.
