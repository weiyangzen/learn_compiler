# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAddressingModes.h

Source group: `group-006487-7f976e9719ce`
Grouped report: `Docs/researches/groups/group-006487-7f976e9719ce_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAddressingModes.h`
Purpose: central inline utility header for ARM immediate encodings, shift/addressing mode packing, NEON/MVE modified immediates, and floating-point immediate conversions. It is shared by MC/codegen/disassembler code.

Important symbols and configuration:
- Namespace `llvm::ARM_AM` contains the target’s canonical encoding helpers.
- Core enums:
  - `ShiftOpc`: shift kinds such as `lsl`, `lsr`, `asr`, `ror`, `rrx`, `uxtw`.
  - `AddrOpc`: `add`/`sub`.
  - `AMSubMode`: addressing submodes `ia`, `ib`, `da`, `db`.
- Addressing-mode pack/unpack helpers:
  - Mode 1: `getSORegOpc`, `getSORegOffset`, `getSORegShOp`.
  - Immediate shifter encodings: `getSOImmVal*`, `isSOImmTwoPartVal*`.
  - Thumb-2 immediate encodings: `getT2SOImmVal*`, `isT2SOImmTwoPartVal`, split helpers.
  - Memory addressing encoders for ARM modes 2/3/4/5/5FP16: `getAM2Opc`, `getAM3Opc`, `getAM4ModeImm`, `getAM5Opc`, `getAM5FP16Opc`, with matching accessors.
- NEON/MVE modified-immediate helpers:
  - `createVMOVModImm`, `decodeVMOVModImm`.
  - Validation/encoding for splat immediates: `isNEONi16splat`, `encodeNEONi16splat`, `isNEONi32splat`, `encodeNEONi32splat`.
- FP immediate conversion helpers:
  - `getFPImmFloat`, `getFP16Imm`, `getFP32Imm`, `getFP64Imm`, plus FP16-in-FP32 variant.

Dependencies and integration role:
- Depends on LLVM bit/float/int utilities (`APFloat`, `APInt`, `bit.h`, `MathExtras`).
- This header is directly consumed by disassembly logic to translate raw fields into canonical operand encodings, and likely by asm parsing / instruction selection / printing to keep all sides of the toolchain consistent.
- Because functions are inline and encode target ABI-visible instruction forms, this header is effectively shared semantic infrastructure rather than a passive declaration file.

Risks:
- Many functions use `llvm_unreachable` or `assert`, so callers must pre-validate encodings correctly.
- Immediate encoding helpers are subtle and architecture-specific; mistakes here propagate widely because the same helpers underpin assembly, disassembly, and codegen.
- Some APIs intentionally encode special cases such as “negative zero” via sentinel-style handling elsewhere; readers should track caller conventions, not assume raw arithmetic semantics.

Study notes:
- Treat this file as the canonical vocabulary for ARM immediate/address operand representation inside LLVM.
- The most useful anchors are `getAM2Opc`/`getAM3Opc`/`getAM5Opc` for memory operands and `getSOImmVal`/`getT2SOImmVal` for ARM vs Thumb-2 immediates.
- `decodeVMOVModImm` is especially relevant when studying NEON/MVE constant materialization or disassembly output formatting.
