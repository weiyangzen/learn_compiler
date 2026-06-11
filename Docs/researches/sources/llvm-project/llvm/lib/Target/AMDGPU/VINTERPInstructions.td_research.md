# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VINTERPInstructions.td

Source group: `group-006466-931be8774998`
Grouped report: `Docs/researches/groups/group-006466-931be8774998_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VINTERPInstructions.td`
- Purpose: defines VINTERP encoding formats, pseudo instructions, SelectionDAG patterns, and real instruction encodings for GFX11-GFX13.
- Important symbols: `VINTERPe` describes the 64-bit encoding layout; `VINTERPe_gfx11` and `VINTERPe_gfx12_gfx13` place opcode bits differently; `VINTERP_Pseudo` / `VINTERP_Real` mark the instruction family with `VINTERP = 1`.
- Operand/profile layer: `VOP3_VINTERP_F32`, `VOP3_VINTERP_F16_t16`, and `VOP3_VINTERP_F16_fake16` define operand types, modifier support, asm syntax, and true16/fake16 behavior.
- Instruction set: pseudo defs cover `v_interp_p10/p2_*` forms plus RTZ/F16 variants under `HasVINTERPEncoding`; `Uses` explicitly model `M0`, `EXEC`, and sometimes `MODE`.
- ISel integration: `VInterpF32Pat`, `VInterpF16Pat`, and `VInterpF16Pat_t16` lower `int_amdgcn_interp_*` intrinsics to the pseudo ops with fixed `clamp = 0` and `wait_exp = 7`.
- Real encodings: multiclasses emit GFX11, GFX12, and GFX13 concrete instructions and manage decoder namespace differences for true16 vs fake16.
- Risks/study notes: true16/fake16 handling is easy to misread because high/low-half extraction, operand register classes, and decoder namespaces all change together; gfx12/gfx13 only consume `op{4-0}` in the visible encoding class, so architecture-specific opcode packing matters.
