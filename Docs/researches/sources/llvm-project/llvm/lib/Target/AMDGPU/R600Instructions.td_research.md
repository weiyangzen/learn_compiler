# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600Instructions.td

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600Instructions.td`
- Purpose: primary TableGen source for R600 instruction definitions, pseudo ops, patterns, operand classes, control-flow forms, texture/export instructions, indirect-addressing pseudos, and selection patterns.
- Important configuration/symbols:
  - operand classes like `SEL`, `BANK_SWIZZLE`, `LITERAL`, `WRITE`, `CLAMP`, `NEG`, `ABS`, `UEM`, `UP`, and complex patterns `ADDRVTX_READ`, `ADDRGA_*`, `ADDRIndirect`.
  - reusable instruction classes `R600_1OP`, `R600_2OP`, `R600_3OP`, `R600_TEX`, `Export*`, `RegisterLoadStore`, pseudo `MOV_IMM`, `PRED_X`, `BRANCH*`, vector `DOT_4`, cube multiclasses, and many ALU ops.
  - pattern fragments for constant/global/param-buffer loads and atomics.
  - `InstrMapping getLDSNoRetOp`, used from C++ to map LDS return ops to no-return forms.
- Integration role:
  - drives generated opcode enums, operand-name tables, predicates, instruction encodings, and many selector matches.
  - defines the pseudos later expanded by `EmitInstrWithCustomInserter`, `R600ExpandSpecialInstrs`, and `expandPostRAPseudo`.
- Dependencies: `R600InstrFormats.td`, generic AMDGPU TableGen infrastructure, custom C++ selector/lowering hooks named in complex patterns.
- Risks:
  - comments explicitly note hard synchronization requirements with C++ enums and builder code (`R600Defines.h`, `R600InstrInfo::buildDefaultInstruction`, operand index enums).
  - many pseudos rely on custom inserters or later passes; missing one stage would leave non-encodable ops.
- Study notes: if you want opcode provenance, start here. For any C++ opcode special case, find the matching TableGen def and operand layout here first.
