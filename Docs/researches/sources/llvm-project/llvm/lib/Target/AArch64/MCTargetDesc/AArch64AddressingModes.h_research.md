# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64AddressingModes.h

Source group: `group-006425-2fff6902d14b`
Grouped report: `Docs/researches/groups/group-006425-2fff6902d14b_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64AddressingModes.h`
- Purpose: header-only utility library for AArch64 immediate/addressing encodings used across assembler, disassembler, MC, and codegen layers.
- Important symbols: `ShiftExtendType` plus helpers such as `getShiftExtendName`, `getShifterImm`, `getExtendEncoding`, `getArithExtendImm`, and `getMemExtendImm` encode/decode shift and extend operands for arithmetic and load/store instructions.
- Immediate encoding logic: `processLogicalImmediate`, `isLogicalImmediate`, `encodeLogicalImmediate`, `decodeLogicalImmediate`, and `isValidDecodeLogicalImmediate` implement the AArch64 `N:immr:imms` logical-immediate scheme. These are core bit-manipulation routines with strict structural validation.
- FP immediate helpers: `getFPImmFloat`, `getFP16Imm`, `getFP32Imm`, and `getFP64Imm` convert between IEEE representations and AArch64’s 8-bit floating immediate encoding.
- AdvSIMD/SVE helpers: a large family of `isAdvSIMDModImmType*` / `encode*` / `decode*` functions classify and build NEON modified immediates; SVE helpers such as `isSVECpyImm`, `isSVEAddSubImm`, `isSVEMoveMaskPreferredLogicalImmediate`, `isSVECpyDupImm`, and `isSVELogicalImm` model immediate forms for SVE instructions.
- Dependencies: uses `APInt`, `APFloat`, `bit_cast`, and LLVM bit utilities like `countl_zero`, `countr_zero`, `isShiftedMask_64`.
- Integration role: shared canonical encoding/validation layer. Other files in this work item call into it, for example `preferGPRForFPImm` checks `isAdvSIMDModImmType4`.
- Risks/study notes: this file is dense and correctness-critical. Many functions assume exact bit-width/alignment preconditions and use `assert`/`llvm_unreachable`; mistakes here propagate into instruction encoding, assembler diagnostics, and pattern legality.
