# Research: sources/llvm-project/llvm/include/llvm/Target/GenericOpcodes.td

Source group: `group-006239-c3a2f5cdc8ff`
Grouped report: `Docs/researches/groups/group-006239-c3a2f5cdc8ff_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/GenericOpcodes.td`
- Purpose: canonical TableGen declaration set for GlobalISel generic machine opcodes that exist before target-specific instruction selection.
- Important symbols/configuration:
  - Base classes:
    - `GenericInstruction : StandardPseudoInstruction` sets `isPreISelOpcode = true` and optional `variadicOpsType`.
    - `ConstrainedInstruction<baseInst>` clones operand structure/commutability and marks FP-environment side effects.
  - Common fields across defs: `OutOperandList`, `InOperandList`, `hasSideEffects`, `mayLoad`, `mayStore`, `isCommutable`, `GISelMatchGenericTypes`, `isBranch`, `isTerminator`, `isBarrier`, `isIndirectBranch`, `isConvergent`.
  - Operand typing conventions are encoded in names like `type0`, `type1`, `ptype0`, `unknown`, `i32imm`, `untyped_imm_0`, `variable_ops`.
  - The file covers large opcode families: scalar integer ops, overflow/saturating/fixed-point ops, FP ops, strict FP variants, memory and atomic ops, vector construction/manipulation/reduction, intrinsics, branches, register access, memory intrinsics, traps, and optimization hints.
- Dependencies/configuration: pure `.td` declarations, but tightly coupled to TableGen instruction schemas such as `StandardPseudoInstruction`, operand classes, and GlobalISel matcher/type-inference logic.
- Integration role: this is foundational target-independent opcode metadata. Generated enums/descriptors from this file are consumed throughout GlobalISel, MIR parsing/printing, legalization, combining, and target lowering.
- Risks:
  - Flags are semantically significant; a wrong `mayLoad`/`mayStore`/`hasSideEffects`/`isConvergent` bit causes optimizer and scheduler miscompiles.
  - `GISelMatchGenericTypes = 1` affects pattern/type matching; missing or extra uses can break instruction selection.
  - Some comments encode nontrivial semantic contracts not enforced by the schema, e.g. `G_SEXT_INREG` immediate meaning, `G_INDEXED_*` addressing mode behavior, or `G_LOAD`/`G_STORE` expectations about `MachineMemOperand`.
  - These opcodes are documented as pre-ISel only; any surviving target-independent op late in the pipeline is usually a bug.
- Study notes: read by opcode family, not linearly. Start with `GenericInstruction`, then memory/branch flags, then strict-FP and variadic conventions, because those cross-cut most consumers.
