# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/MachineIRBuilder.h

Source group: `group-006172-3f4f8428603e`
Grouped report: `Docs/researches/groups/group-006172-3f4f8428603e_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/MachineIRBuilder.h`
- Purpose: declares the main builder API for constructing and inserting generic MIR instructions with type-aware helpers, debug metadata propagation, and optional change observation/CSE integration.
- Important symbols: `MachineIRBuilderState`, `DstOp`, `SrcOp`, and `MachineIRBuilder`. `State` tracks `MachineFunction`, `TargetInstrInfo`, `MachineRegisterInfo`, current `DebugLoc`, PC sections, MMRA metadata, deactivation symbol, insertion point, `GISelChangeObserver`, and optional `GISelCSEInfo`.
- Important builder infrastructure: insertion-point setters (`setMF`, `setMBB`, `setInstr`, `setInstrAndDebugLoc`), observer controls, `buildInstrNoInsert`, `insertInstr`, generic `buildInstr`, and many validation helpers. `DstOp`/`SrcOp` abstract over registers, LLTs, regclasses, predicates, immediates, and builder-produced defs.
- Instruction coverage: the API spans debug intrinsics, constants, copies, pointer arithmetic/casts, loads/stores, merges/unmerges, vector construction/shuffles/subvectors, control flow, compares/selects, atomic ops, FP ops, integer ops, reductions, memory transfers, traps, bitfield ops, rotates, FP environment/mode ops, and intrinsic emission.
- Dependencies: central dependencies are `MachineInstrBuilder`, `MachineBasicBlock`, `MachineRegisterInfo`, `TargetLowering`, `TargetOpcodes`, `Module`/IR metadata types, and `GISelChangeObserver`. Many helper methods also depend on target lowering choices, especially booleans and vector index types.
- Integration role: this is the construction backbone for GlobalISel passes, legalizers, lowerers, and combines. It standardizes opcode emission, type/register creation, metadata propagation, and observer notifications, making MIR rewrites less error-prone.
- Risks: the API is huge and overloaded, so using the wrong helper can silently encode the wrong generic opcode shape or type relation. `DstOp` and `SrcOp` unions impose kind-sensitive access rules, and many methods rely on documented preconditions rather than visible runtime checks.
- Study notes: start with the state model and operand wrappers, then learn the small generic core (`buildInstr`, insertion-point control, metadata propagation). After that, treat the rest as categorized convenience APIs: memory, scalar/vector casts, control flow, atomics, FP, and reductions.
