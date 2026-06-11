# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructions.td

Source group: `group-006436-f0b8475d3eb5`
Grouped report: `Docs/researches/groups/group-006436-f0b8475d3eb5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUInstructions.td`
- Purpose: shared AMDGPU TableGen instruction/pattern definitions. This file provides common instruction base classes, operand classes, predicates, pattern fragments, address-space-specific load/store/atomic fragments, and reusable legalization/selection helpers.
- Important symbols/configuration: `AddrSpaces` defines numeric AMDGPU address spaces; `AMDGPUInst` and `AMDGPUShaderInst` establish common instruction properties and pack `isRegisterLoad`/`isRegisterStore` into `TSFlags`; `AMDGPUShaderInst` adds a 32-bit `Inst` field.
- Predicate and operand framework: `FP16Denormals`, `FP32Denormals`, `IEEEModeEnabled`, `FMA`, `InstFlag`, `CustomOperandClass`, `CustomOperand`, `ImmOperand`, `ValuePredicatedOperand` define parser/matcher-time configuration that later drives both asm parsing and instruction selection.
- Pattern infrastructure: many `PatFrag` helpers capture common forms such as one-use operations, canonicalized operands, constrained shifts (`csh_mask_*`, `cshl_*`, `csrl_*`, `csra_*`), compare condition sets (`COND_*`), texture type tests, zero immediates, and math idioms like `imad`, `POW_Common`, `RcpPat`, `IMad24Pat`, `UMad24Pat`.
- Memory/atomic integration: the `AddressSpaceList`/`Aligned` scaffolding plus `foreach` expansions generate a large matrix of `load_*`, `store_*`, `extload*`, `truncstore*`, `atomic_load_*`, `atomic_store_*`, and atomic op multiclasses across global/flat/local/private/region/constant spaces. This is key shared matcher infrastructure for both SDAG and GlobalISel.
- Dependencies: relies on LLVM TableGen classes like `Instruction`, `Pat`, `PatFrag`, `SDNode`, `Operand`, `OperandWithDefaultOps`, and target-side helpers referenced in embedded C++ snippets such as `SITargetLowering`, `SIMachineFunctionInfo`, `AMDGPUOperand`, `VT`, and `MF`.
- Integration role: this file is a common source for generated selector tables, instruction metadata, asm operand parsing rules, and pattern matching behavior used across the AMDGPU backend.
- Risks: several fragments contain backend-specific embedded C++ and some explicit TODO/FIXME markers (`GISelPredicateCode = return true`, legalizer comments, direct `fsqrt` selection note), so behavior can diverge between SelectionDAG and GlobalISel or become brittle when shared helpers evolve. The heavy `foreach`/multiclass expansion also makes generated output large and difficult to audit manually.
- Study notes: read top-down in layers: base instruction classes, operand definitions, patfrags, then address-space load/store generation. When debugging a selected opcode, search for the originating `Pat`/`PatFrag` family here before looking at generated matcher tables.
