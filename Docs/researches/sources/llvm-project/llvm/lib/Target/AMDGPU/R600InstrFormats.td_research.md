# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/R600InstrFormats.td

Source group: `group-006453-2bc8ebd31b92`
Grouped report: `Docs/researches/groups/group-006453-2bc8ebd31b92_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/R600InstrFormats.td`
- Purpose: low-level TableGen encoding/layout definitions for R600-family ALU, LDS, VTX, TEX, CF, and export/RAT instruction words.
- Key symbols/configuration:
  - predicates `isR600`, `isR600toCayman`, and wrapper `R600Pat`.
  - base instruction class `InstR600`, which maps semantic properties into `TSFlags` bits (`Trig`, `Op1/2/3`, `isVector`, `VTXInst`, `TEXInst`, `ALUInst`, LDS/export markers, `FlagOperandIdx`, `HasNativeOperands`).
  - encoding word classes such as `R600ALU_Word0`, `R600ALU_Word1_OP2/OP3`, `VTX_WORD*`, `TEX_WORD*`, `CF_*`, `CF_ALLOC_EXPORT_*`.
- Dependencies: consumed by `R600Instructions.td`; `TSFlags` bits are decoded by `R600InstrInfo.cpp`.
- Integration role: this is the ABI/binary-tooling foundation for emitted instruction encoding and for many backend predicates that inspect `TSFlags`.
- Risks: `TSFlags` bit positions are a hard contract with C++ macros/helpers. Any format-field or bit-position drift would silently break instruction classification, flag handling, and encoding.
- Study notes: this file explains why C++ code can ask coarse questions like “is this ALU/vector/LDS/export/native-operands?” without hardcoding opcodes.
