# Research: sources/llvm-project/llvm/lib/Target/ARM/AsmParser/ARMAsmParser.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/ARM/AsmParser/ARMAsmParser.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/AsmParser/ARMAsmParser.cpp/chunk-a2665d64c7d2-00001-of-00002_research.md` |
| 2 | 262144-493137 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/AsmParser/ARMAsmParser.cpp/chunk-a2665d64c7d2-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a2665d64c7d2-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/ARM/AsmParser/ARMAsmParser.cpp`

This chunk is the first half of LLVM’s ARM target assembly parser. Its purpose is to turn ARM/Thumb/MVE/NEON assembly syntax into `MCInst` operands/instructions, while enforcing target feature constraints, parsing GNU-compatible aliases, handling ARM-specific directives, and managing predication state such as IT/VPT blocks.

Important symbols and configuration:
- `ImplicitItMode` controls acceptance/emission behavior for conditional instructions outside explicit IT blocks: `always`, `never`, `arm`, `thumb`.
- `AddBuildAttributes` optionally emits target build attributes from the selected subtarget.
- `UnwindContext` records `.fnstart`, `.cantunwind`, `.personality`, `.handlerdata`, `.personalityindex`, and frame-pointer state for EHABI unwind directives.
- `ARMMnemonicSets` classifies CDE mnemonics, including VPT/IT predicable forms and dual-register CDE instructions.
- `ARMAsmParser` owns parser state: target register info, unwind state, mnemonic sets, `.req` register aliases, Thumb label state, IT/VPT state, and pending implicit-IT instructions.
- `ARMOperand` is the central parsed operand representation. It uses a tagged union for condition codes, immediates, registers, register lists, memory operands, vector lists/lanes, coprocessor operands, barrier options, bitfields, modified immediates, and tokens.

Key parser behavior visible here:
- IT block state tracks condition, mask, current slot, explicit/implicit origin, and pending conditional instructions. `flushPendingInstructions()` emits an implicit `t2IT` followed by queued conditional instructions.
- VPT state mirrors IT-mask progression for MVE vector predication.
- Register parsing uses generated `MatchRegisterName`, manual aliases such as `r13/sp`, `ip`, `a1`, `v1`, `fp`, and `.req` aliases. D16-D31 are rejected when `FeatureD32` is absent unless explicitly allowed.
- Operand predicates such as `isAddrMode2`, `isMemImm12Offset`, `isT2SOImm`, `isNEONi32splat`, and many vector-list predicates are used by TableGen-generated matcher code to decide instruction forms.
- Operand adders translate parsed operands into `MCInst` operands, including scaled immediates, ARM addressing-mode encodings via `ARM_AM`, special `#-0` handling using `INT32_MIN`, NEON immediate encodings, and MVE register-range super-register mapping.
- `parseRegisterList()` supports GPR, SPR, DPR, VPR, APSR, Q-as-D-pair expansion, duplicate warnings, ordering checks, range syntax, RA authentication-code restrictions, lazy load/store allowances, and VSCCLRM-specific encoding adjustment.
- `parseVectorList()` handles `{d0-d3}`, `{q0-q1}`, lane suffixes, all-lanes syntax, GNU-style bare D/Q operands, and MVE Q0-Q7 restrictions.
- `parseMemory()` handles `[base]`, `[base, #imm]`, `[base, reg, shift]`, alignment suffixes, pre-index writeback `!`, negative zero, and GPR/MVE memory classification.
- `splitMnemonic()` and `getMnemonicAcceptInfo()` implement extensive ARM-specific suffix logic for condition codes, `s` flag-setting, CPS interrupt modifiers, IT/VPT masks, and MVE VPT `t/e` suffixes.
- `parseInstruction()` begins by applying mnemonic aliases, handling `.req`, splitting mnemonic suffixes, rejecting Thumb1 unsupported predication, creating leading mnemonic operands, parsing IT/VPT masks, and adding synthetic condition/flag/VPT operands for matcher consumption.

Dependencies and integration:
- Depends heavily on LLVM MC infrastructure: `MCAsmParser`, `MCTargetAsmParser`, `MCInst`, `MCExpr`, `MCStreamer`, `MCRegisterInfo`, `MCSubtargetInfo`.
- Integrates with generated matcher code through `ARMGenAsmMatcher.inc`, `MatchOperandParserImpl`, operand predicate methods, converter methods, and custom diagnostic enums.
- Uses ARM target metadata from `ARMBaseInfo`, `ARMAddressingModes`, `ARMInstPrinter`, register classes in `ARMMCRegisterClasses`, feature bits from `ARMFeatures`, and system register/banked register lookup helpers.
- Emits target-specific stream records through `ARMTargetStreamer`, especially build attributes and, elsewhere in the file, directives.
- Acts as the bridge between textual ARM assembly syntax and the generic LLVM MC assembler pipeline.

Risks and sharp edges:
- Many behaviors are encoded as manual mnemonic/string special cases rather than generated tables; adding new instructions or suffixes can require edits in multiple places.
- Negative-zero handling relies on sentinel `std::numeric_limits<int32_t>::min()`/`INT32_MIN`; consumers must preserve that convention.
- Several functions intentionally accept GNU assembler compatibility syntax, which can blur grammar boundaries, especially `$`-prefixed operands, omitted paired registers, bare vector registers, and optional hashes.
- Operand classification often treats non-constant expressions as relocatable/fixup-compatible; constant-vs-symbolic distinctions directly affect matching and diagnostics.
- Register-list logic mixes encoding order, register class membership, Q-to-D expansion, and instruction-specific exceptions, making off-by-one or class mismatch bugs plausible.
- IT/VPT state is parser-global and instruction-stream-sensitive; failures to flush, rewind, or advance correctly can silently alter emitted instruction order or predication.

Study notes:
- Start with `ARMOperand`: matcher predicates and `add*Operands` methods define the parser’s contract with TableGen instruction definitions.
- Then study `parseInstruction()` plus `splitMnemonic()` to understand how ARM suffix syntax becomes explicit operands.
- For addressing bugs, trace `parseMemory()` into `isAddrMode*` predicates and matching `addAddrMode*Operands`.
- For Thumb predication behavior, focus on `ImplicitItMode`, `ITState`, `flushPendingInstructions()`, and branch conversion helpers.
- This is only chunk 1 of 2; directive bodies, instruction matching/emission completion, validation routines, and parser registration are not visible here.

### Chunk 2: `chunk-a2665d64c7d2-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/ARM/AsmParser/ARMAsmParser.cpp`

This chunk covers the later ARM assembler parser pipeline: operand/mnemonic normalization, semantic validation after TableGen matching, opcode rewriting/alias lowering, directive parsing, near-miss diagnostics, architecture-extension feature toggling, and target parser registration.

**Purpose and Integration Role**

The visible code sits between textual ARM/Thumb assembly and emitted `MCInst`s. It refines parsed operands before matching, validates constraints TableGen cannot express, rewrites pseudo/alias forms into real opcodes, advances IT/VPT block state, emits instructions/directives through `MCStreamer`/target streamer APIs, and registers `ARMAsmParser` for ARM/Thumb little/big endian targets.

**Important Symbols and Behavior**

- `validateInstruction(MCInst &, OperandVector &, unsigned)` enforces context-sensitive ARM rules: IT/VPT legality, register-list restrictions, writeback conflicts, branch ranges, Thumb immediate relocation requirements, CDE coprocessor configuration, MVE register overlap rules, hint/barrier predicability, and several ARM/Thumb unpredictable cases.
- `processInstruction(...)` rewrites matched instructions into preferred or real encodings. Examples include:
  - Thumb narrow/wide selection respecting `.w`.
  - `ldr =imm` constant-pool pseudo lowering to `MOV`/`MVN`/`MOVW` when possible, otherwise constant pool load.
  - NEON `VLD`/`VST` complex aliases expanded into concrete opcodes with computed register spacing.
  - push/pop and single-register load/store multiple aliases converted to load/store forms.
  - shift aliases lowered to `MOV`/shift opcodes.
  - IT/VPT state initialized on `ITasm`, `t2IT`, and MVE VPT opcodes.
- `MatchInstruction(...)` implements implicit IT block handling for Thumb2: it attempts match inside existing implicit IT, outside IT, then in a new implicit IT block.
- `matchAndEmitInstruction(...)` orchestrates matching, validation, repeated post-processing, IT/VPT advancement, pending conditional instruction buffering, and final `Out.emitInstruction`.
- Directive entrypoint `ParseDirective(...)` dispatches ARM-specific directives including mode changes, unwind directives, literal emission, target feature directives, `.inst`, `.ltorg`, `.thumb_set`, and COFF SEH directives.
- Directive helpers include `.thumb`, `.arm`, `.thumb_func`, `.syntax`, `.code`, `.req`/`.unreq`, `.arch`, `.cpu`, `.fpu`, EHABI unwind directives, `.inst[.n/.w]`, `.align`, and Windows ARM SEH directives.
- `FilterNearMisses`/`ReportNearMisses` convert matcher near misses into cleaner diagnostics, suppressing duplicates and feature-noise.
- `enableArchExtFeature` maps named architectural extensions to feature bitsets and applies/clears them transitively after checking base architecture compatibility.
- `validateTargetOperandClass` supplies custom operand matching for literal immediates, mod immediates, and ARMv8 `sp` acceptance in `rGPR`.
- `isMnemonicVPTPredicable` recognizes MVE vector-predicable mnemonics using special cases plus a prefix table.
- `LLVMInitializeARMAsmParser()` registers this parser for `ARMLE`, `ARMBE`, `ThumbLE`, and `ThumbBE`.

**Dependencies Visible in the Chunk**

The implementation depends heavily on LLVM MC layer types and ARM backend generated data: `MCInst`, `MCOperand`, `MCInstrDesc`, `MCStreamer`, `MCAsmParser`, `MCExpr` subclasses, `MCSubtargetInfo`, `FeatureBitset`, `MCSymbol`, `ARM::` opcode/register/feature enums, `ARM_AM`, `ARMCC`, `ARMVCC`, `ARMBuildAttrs`, `ARMGenAsmMatcher.inc`, and target streamer methods such as `emitCode16`, `emitArch`, `emitFPU`, `emitFnStart`, `emitInst`, and ARM Win CFI emitters.

**Risks and Maintenance Notes**

- Much logic is manually opcode-indexed and operand-indexed. Comments repeatedly note that some validation should ideally be TableGen-generated; operand-order mistakes are a major risk.
- `processInstruction` mutates `MCInst` in many branches and loops until stable, so a new transform can accidentally chain with existing rewrites.
- IT/VPT state must advance only after validation/processing; this ordering is intentionally preserved to avoid inconsistent legality checks.
- NEON VLD/VST alias lowering uses arithmetic on register enum values plus computed spacing. This assumes register numbering layouts remain compatible.
- Directive parsing mixes object-format-specific behavior: ELF-only target directives and COFF-only SEH directives are selected in `ParseDirective`.
- `enableArchExtFeature` has a local extension table with FIXME comments; drift from target parser/TableGen feature definitions is possible.
- Several diagnostics use source-level `Operands` indexes rather than `MCInst` indexes, so changes to operand construction can misplace errors.

**Study Notes**

Read this chunk as the ARM assembler’s “semantic repair and policy” layer: TableGen handles broad syntax matching, while this code handles architectural special cases, GNU compatibility aliases, preferred encodings, mode state, and user-facing diagnostics. The most important flows are `matchAndEmitInstruction -> MatchInstruction -> validateInstruction -> processInstruction -> emitInstruction`, and `ParseDirective -> parseDirective* -> target streamer`. For debugging assembly behavior, check whether a case is rejected in `validateInstruction`, rewritten in `processInstruction`, or filtered earlier by `checkTargetMatchPredicate` / generated matcher diagnostics.
