# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VOPCInstructions.td

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOPCInstructions.td`
- Purpose: TableGen source for AMDGPU `VOPC` compare/class instructions, covering pseudo ops, real encodings, aliases, DAG patterns, DPP/SDWA variants, and per-generation opcode mappings.
- Important symbols:
  - `VOPCe`, `VOPC_SDWAe`, `VOPC_SDWA9e`: base bit encodings for 32-bit VOPC and SDWA forms.
  - `VOPC_Profile`, `VOPC_NoSdst_Profile`, `_t16`/`_fake16` multiclasses: operand/regclass/asm policy for normal vs no-`sdst` compares and true16/fake16 modes.
  - `VOPC_Pseudo`, `VOPC_Real`, `VOPC_SDWA_Pseudo`, `VOPCInstAlias`: split pseudo selection patterns from concrete ISA encodings and assembler spellings.
  - `VOPC_Pseudos`, `VOPCX_Pseudos`: generate `v_cmp*` and `v_cmpx*` families, including `nosdst` EXEC-writing forms.
  - `ICMP_Pattern`, `FCMP_Pattern`, `VOPCClassPat64*`: SelectionDAG lowering patterns for integer compare, FP compare, and `fp_class`.
- Dependencies and integration:
  - Builds on `VOPProfile`, `VOP3_Pseudo`, DPP/SDWA helpers, register classes, predicates, and encoding helpers defined elsewhere in AMDGPU TableGen.
  - Included from `VOPInstructions.td`, so it contributes directly to instruction definitions, asm parsing/printing, decoder tables, and DAG selection for AMDGPU backends.
- Configuration/detail notes:
  - Wave-size-sensitive aliases expose `vcc_lo` for wave32 and `vcc` for wave64.
  - `DefExec`/`DefVcc` flags separate pure compare-result writes from EXEC-masking `cmpx` behavior.
  - GFX6/7, VI, GFX10, GFX11+, and true16/fake16 variants are all encoded explicitly with separate opcode blocks.
- Risks:
  - Heavy macro generation and repeated per-generation opcode tables make drift easy.
  - `HasNoSdstCMPX`, true16 predicates, and `postEncodeVOPCX` are subtle control points; mistakes here would affect assembler syntax or EXEC/VCC side effects.
  - DPP/DPP8/SDWA availability is predicate-driven and easy to misconfigure.
