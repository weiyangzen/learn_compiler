# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/AMDGPUAsmParser.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/AMDGPUAsmParser.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/AMDGPUAsmParser.cpp/chunk-810a6b785145-00001-of-00002_research.md` |
| 2 | 262144-357237 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/AMDGPUAsmParser.cpp/chunk-810a6b785145-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-810a6b785145-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/AMDGPUAsmParser.cpp`

Partial chunk: bytes 0-262144 of a larger AMDGPU assembler parser implementation.

**Purpose**

This file implements LLVM MC assembly parsing for AMDGPU/SI-family assembly. The visible chunk covers operand modeling, register parsing, literal/immediate handling, mnemonic variant selection, instruction validation, kernel metadata directives, and target-specific assembler directives that emit AMDGPU code object metadata.

**Important Symbols And Configuration**

- `AMDGPUOperand`: custom `MCParsedAsmOperand` with token, immediate, register, and expression forms.
  - Tracks source locations, MC operand index, immediate type, FP/int input modifiers, and forced literal modifiers `lit()` / `lit64()`.
  - Contains many predicate methods used by TableGen-generated matchers, such as `isVSrc_f32`, `isSSrc_b64`, `isSDWAOperand`, `isBoolReg`, and many register/immediate class checks.
  - Converts parsed operands into `MCInst` operands via `addImmOperands`, `addLiteralImmOperand`, `addRegOperands`, and modifier-aware helpers.

- `AMDGPUOperand::ImmTy`: large enum for parsed modifier/immediate categories: offsets, cache policy, DPP/SDWA controls, image format/dim fields, wait counters, matrix/WMMA/MFMA modifiers, etc.

- `AMDGPUAsmParser`: main `MCTargetAsmParser` subclass.
  - Uses generated matcher declarations from `AMDGPUGenAsmMatcher.inc`.
  - Stores parser state: forced encoding size, forced DPP/SDWA mode, hardware mode, kernel scope register accounting, optional `.amdgpu_info` data.
  - Provides feature predicates like `isGFX10Plus`, `has64BitLiterals`, `hasTrue16Insts`, `hasFlatOffsets`, `hasKernargPreload`.

- `KernelScopeInfo`: tracks SGPR/VGPR/AGPR usage for non-HSA-style kernel scope and writes synthetic symbols like `.kernel.sgpr_count`, `.kernel.vgpr_count`, `.kernel.agpr_count`.

- Register parsing:
  - Supports regular prefixes `v`, `s`, `ttmp`, `acc`, `a`.
  - Supports scalar/vector ranges like `v[0:3]`, lists like `[s0,s1]`, and `.l` / `.h` subregister suffixes.
  - Maps special register names such as `exec`, `vcc`, `flat_scratch`, `xnack_mask`, `m0`, `null`, `lds_direct`, and inline-value source registers.

- Mnemonic variant handling:
  - `parseMnemonicSuffix` recognizes `_e32`, `_e64`, `_dpp`, `_sdwa`, `_e64_dpp`.
  - `getMatchedVariants` restricts TableGen matcher variants based on forced encoding suffixes.
  - `checkTargetMatchPredicate` rejects mismatched forced encodings and handles VOPD/VOPD3 retry logic.

- Directive parsing visible here:
  - `.amdgcn_target`
  - `.amdhsa_kernel`
  - `.amdhsa_code_object_version`
  - `.amd_kernel_code_t`
  - `.amdgpu_hsa_kernel`
  - `.amd_amdgpu_isa`
  - HSA metadata blocks
  - PAL metadata blocks
  - `.amdgpu_lds`
  - `.amdgpu_info`

**Dependencies**

This parser is tightly integrated with LLVM MC infrastructure:

- MC parsing/emission: `MCAsmParser`, `MCTargetAsmParser`, `MCInst`, `MCOperand`, `MCExpr`, `MCStreamer`, `MCContext`, `MCSymbol`.
- AMDGPU target metadata and descriptors: `AMDGPUMCTargetDesc`, `AMDGPUTargetStreamer`, `AMDGPUMCKernelDescriptor`, `AMDKernelCodeT`, HSA/PAL metadata support.
- AMDGPU instruction/register utilities: `SIInstrInfo`, `SIDefines`, `AMDGPUBaseInfo`, `AMDGPUAsmUtils`, generated `AMDGPUGenAsmMatcher.inc`.
- LLVM numeric helpers: `APFloat`, `APInt`, bit utilities, target feature bitsets.

**Integration Role**

This file is the bridge from textual AMDGPU assembly to validated `MCInst` plus emitted AMDGPU object metadata. It cooperates with generated matcher code: this file supplies operand predicates/converters and custom parsers, while TableGen-generated code chooses opcodes and operand layouts.

It also owns ABI-relevant assembly directives. `.amdhsa_kernel` builds an `MCKernelDescriptor`, computes SGPR/VGPR resource blocks, validates user SGPR counts, wave size, preload fields, accum offsets, and emits the descriptor through `AMDGPUTargetStreamer`. `.amdgpu_info` accumulates function/resource/call/type-id records and emits them at EOF.

**Validation Highlights**

The visible chunk performs substantial target-specific semantic validation after matcher success:

- Literal constraints:
  - SOP and VOP literal uniqueness.
  - VOP3 literal feature support.
  - 64-bit literal restrictions and `lit64` placement.
  - Constant bus limits, including SGPR/literal counting.

- Register constraints:
  - Subtarget register availability.
  - VCC wave-size compatibility.
  - VOPD/VOPD3 register-bank constraints.
  - AGPR load/store restrictions.
  - VGPR alignment for targets requiring aligned VGPR tuples.
  - MAI/MFMA source/destination overlap rules.

- Instruction modifier constraints:
  - DPP source restrictions.
  - SDWA/movrel source restrictions.
  - `op_sel`, true-16 suffix compatibility, `neg_lo`/`neg_hi`.
  - `lds_direct` target/instruction/source-position restrictions.
  - integer clamp feature support.

- Memory/image constraints:
  - MIMG dmask, gather dmask, data size, address size, MSAA dim, D16 support.
  - Flat/SMEM/buffer offset ranges by target generation.
  - Cache policy/coherency bits, GFX12 temporal hint/scope validation.
  - DS/GDS/GWS restrictions.
  - TFE invalid on buffer stores.

**Risks And Fragile Areas**

- The parser is highly stateful: token lookahead, unlexing, forced encoding flags, pending parser errors, and source locations all affect diagnostics and matching.
- Literal handling is subtle. FP immediates are parsed as double then converted to expected operand semantics; comments note host floating-point concerns and ambiguous 64-bit encoding behavior.
- Feature gating is scattered across parsing, matching, and validation. Adding a new GPU generation or operand modifier likely requires updates in several places.
- Many diagnostics depend on locating parsed operands by `ImmTy` or `MCOpIdx`; incorrect operand insertion/conversion can point errors at the wrong token.
- Some checks intentionally approximate or defer deeper legality, e.g. comments around image atomic dmask and duplicated GPR block calculation.
- ABI directives mix expression handling with immediate evaluation. Some fields require resolvable expressions, while others preserve `MCExpr`; this distinction is important for relocatable assembly behavior.

**Study Notes**

Start by understanding `AMDGPUOperand`: most matcher predicates and operand conversions live there. Then trace one instruction through `parseInstruction` → `parseOperand` / custom matcher parsers → `MatchInstructionImpl` → `validateInstruction` → `emitInstruction`.

For ABI work, focus on `.amdhsa_kernel`, `calculateGPRBlocks`, `initializeGprCountSymbol`, and `updateGprCountSymbols`. These control resource accounting and kernel descriptor fields, making them especially relevant to binary compatibility and code object correctness.

For ISA-extension work, expect to touch all of these areas: operand predicates, modifier parsing, feature predicates, instruction validation, and sometimes generated matcher definitions outside this visible chunk.

### Chunk 2: `chunk-810a6b785145-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AsmParser/AMDGPUAsmParser.cpp`

**Purpose:** This chunk implements a large portion of the AMDGPU assembly parser’s operand parsing, validation, and parsed-operand-to-`MCInst` conversion logic. It covers symbolic/numeric immediates, target-specific modifiers, wait counters, hardware registers, send messages, swizzles, DPP/SDWA/VOP3/VOPD conversions, and parser registration.

**Important symbols/configuration:**
- Format parsing: `parseFORMAT`, `parseSymbolicOrNumericFormat`, `parseUfmt`, `parseDfmtNfmt`.
- Wait/dependency counters: `parseSWaitCnt`, `parseCnt`, `encodeCnt`, `parseDepCtr`, `depCtrError`.
- Structured immediates: `parseStructuredOpFields`, `validateStructuredOpFields`, used by `parseHwreg` and `parseWaitEvent`.
- Target-specific immediates: `parseHwreg`, `parseSendMsg`, `parseSwizzle`, `parseGPRIdxMode`, `parseDPP8`, `parseDPPCtrl`, `parseEndpgm`.
- Instruction converters: `cvtExp`, `cvtMubufImpl`, `cvtVOP3`, `cvtVOP3P`, `cvtVOP3DPP`, `cvtDPP`, `cvtSDWA`, `cvtVINTERP`, `cvtVOP3Interp`, `cvtScaledMFMA`, `cvtSWMMAC`, `cvtVOPD`.
- Operand predicates: `isSWaitCnt`, `isDepCtr`, `isHwreg`, `isSendMsg`, `isWaitEvent`, `isSwizzle`, `isGPRIdxMode`, `isDPP8`, `isDPPCtrl`, `isBLGP`, `isS16Imm`, `isU16Imm`, `isEndpgm`, `isSplitBarrier`.
- Parser registration and matcher integration: `LLVMInitializeAMDGPUAsmParser`, generated `AMDGPUGenAsmMatcher.inc`, `parseCustomOperand`, `validateTargetOperandClass`.

**Dependencies:** The code depends heavily on LLVM MC-layer types (`MCInst`, `MCOperand`, `MCExpr`, `MCInstrDesc`, `MCRegister`, `SMLoc`, `AsmToken`), AMDGPU target metadata (`MII`, `STI`, `MRI`, `SIInstrFlags`, `AMDGPU::OpName`), and AMDGPU helper namespaces such as `MTBUFFormat`, `DepCtr`, `Hwreg`, `SendMsg`, `WaitEvent`, `Swizzle`, `VGPRIndexMode`, `DPP`, `SDWA`, `Exp`, and `VOPD`.

**Integration role:** This is glue between textual AMDGPU assembly syntax and LLVM’s machine-code representation. Parse functions create `AMDGPUOperand` objects, validators enforce target-specific legality, and converter functions lay operands into the exact `MCInst` order expected by generated instruction descriptions and encoders. The generated matcher calls custom parsers and then uses `validateTargetOperandClass` to reconcile parsed operands with generated match classes.

**Risks and edge cases:**
- Many converters depend on exact operand ordering and named operand indices; changes to TableGen instruction definitions can silently break conversion if dummy/tied operands are not updated.
- Several paths are GPU-generation-sensitive, for example GFX10+ format syntax, GFX9+ swizzle modes, GFX11 wait-event naming, pre-GFX11 `bound_ctrl`, and DPP feature support.
- Optional immediates are tracked by `ImmTy`; duplicate or missing operands may only surface through later matcher/encoder failures unless explicitly checked.
- Structured immediates currently parse numeric values only; comments note symbolic values are not yet supported.
- `parseSOPPBrTarget` emits errors but still returns `Success`, relying on diagnostic flow rather than parse failure.
- `parseEndpgm` treats a failed expression parse as “operand absent,” which is intentional for optional syntax but can mask malformed optional operands depending on parser behavior.

**Study notes:**
- The recurring pattern is: parse target syntax into `AMDGPUOperand`, classify by `ImmTy`, then converters use `OptionalImmIndexMap` plus `addOptionalImmOperand`.
- `cvtVOP3P`, `cvtVOP3DPP`, and `cvtSDWA` are the densest areas because they reconcile instruction variants, tied operands, input modifiers, packed-half modifiers, and target-specific pseudo operands.
- `parseStructuredOpFields` is a reusable mini-parser for `{ field: value }` syntax and is worth understanding before studying `hwreg` or wait-event parsing.
- The final generated matcher include is central: much of this file provides custom parsing/conversion hooks consumed by generated AMDGPU assembly matching code.
