# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/AMDGPUDisassembler.cpp

Source group: `group-006447-a3ae4481e301`
Grouped report: `Docs/researches/groups/group-006447-a3ae4481e301_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Disassembler/AMDGPUDisassembler.cpp`
- Purpose: Runtime MC disassembler for AMDGPU ISA plus AMDHSA kernel-descriptor decoding. It turns raw bytes into `MCInst`s, patches in synthetic operands the decoder tables omit, resolves literals/immediates/register classes, and prints kernel descriptor directives for `.kd` symbols.
- Main flow:
  - Constructor initializes subtarget-dependent state, validates supported ISAs (VI/GFX10+ here), and interns UC version symbolic expressions used by version immediates.
  - `getInstruction` is the decode dispatcher. It tries 128-bit, 96-bit, 64-bit, then 32-bit decode tables depending on subtarget/features, rewinding `Bytes` between attempts.
  - After table decode, it runs fixup passes: `decodeImmOperands`, DPP/VOP/DPP8 conversions, DS `gds` insertion, cache policy defaults, TFE/SWZ placeholders, MIMG widening/shrinking, tied operand repair, literal handling for FMA-any-K, and validation like GFX12 buffer offset non-negativity.
- Important symbols and behavior:
  - Decoder helpers/macros (`DECODE_OPERAND_*`, `decodeSrcOp`, `decodeAV10`, `decodeSrcRegOrImm*`) bridge raw bitfields to operand classes and inline constants.
  - `decodeLiteralConstant`, `decodeMandatoryLiteralConstant`, `decodeLiteral64Constant`, and `decodeImmOperands` reconstruct inline/literal immediates according to operand type, including BF16/F16/V2FP16 special cases.
  - `convertMIMGInst` is a major normalization pass: it recomputes `vdata`/`vaddr` register tuple widths from dmask, D16, TFE, NSA mode, dimension, and addressing mode, then swaps opcode and register classes accordingly.
  - `convertTrue16OpSel`, `collectVOPModifiers`, `convertVOP3DPPInst`, `convertVOP3PDPPInst`, `convertVOPCDPPInst`, `convertMacDPPInst` repair synthetic operands not fully represented in raw encodings.
  - Kernel-descriptor support lives in `decodeKernelDescriptor*`, `decodeCOMPUTE_PGM_RSRC{1,2,3}`, `onSymbolStart`, and helpers that validate reserved bits/bytes and emit `.amdhsa_*` directives.
- Dependencies and integration role:
  - Consumes generated tables from `AMDGPUGenDisassemblerTables.inc`.
  - Uses `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `AMDGPUMCExpr`, `AMDGPUAsmUtils`, `AMDGPUBaseInfo`, `AMDHSAKernelDescriptor`, and ELF symbol typing.
  - Integrates with `TargetRegistry` via `LLVMInitializeAMDGPUDisassembler`, and with symbolic branch labeling through `AMDGPUSymbolizer`.
- Risks and sharp edges:
  - Decode correctness is highly feature-order-dependent; `getInstruction` relies on careful table ordering to resolve overlapping encodings.
  - `Bytes` and `HasLiteral/Literal` are mutable decode state; many helpers assume correct sequencing and rewind discipline.
  - Some instruction families need post-decode opcode replacement (`MIMG`, MFMA/WMMA f8f6f4 variants). Missing a fixup yields round-trip mismatches rather than outright failure.
  - DS/GFX11+ and GFX12 rules are encoded both in tables and fixups; the disassembler compensates for absent encoded operands by inserting defaults, which can hide malformed binaries unless explicit validation exists.
- Study notes:
  - For instruction decode issues, trace `getInstruction` first, then the relevant `convert*` pass, then the operand decoders.
  - For kernel descriptor work, read `decodeKernelDescriptorDirective` together with `decodeCOMPUTE_PGM_RSRC{1,2,3}`; that is effectively the disassembly policy for AMDHSA metadata.
