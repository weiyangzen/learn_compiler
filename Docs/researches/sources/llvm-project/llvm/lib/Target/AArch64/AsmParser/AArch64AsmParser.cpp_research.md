# Research: sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/AArch64AsmParser.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/AArch64AsmParser.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/AArch64AsmParser.cpp/chunk-5e3f259d3813-00001-of-00002_research.md` |
| 2 | 262144-322111 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/AArch64AsmParser.cpp/chunk-5e3f259d3813-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5e3f259d3813-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/AArch64AsmParser.cpp`

**Purpose:** Implements the AArch64 target assembly parser, converting textual AArch64 assembly operands/instructions into LLVM MC operands and `MCInst`s. This chunk covers parser class setup, operand representation, register/vector/matrix parsing, system-instruction aliases, immediate/relocation parsing, semantic validation, diagnostics, and the beginning of instruction match/emission.

**Important symbols/configuration:**
- `AArch64AsmParser : MCTargetAsmParser`: target parser state and hooks for LLVM MC parsing.
  - Tracks `Mnemonic`, `.req` register aliases via `RegisterReqs`, target flags `IsILP32` and `IsWindowsArm64EC`.
  - Installs directive aliases: `.hword -> .2byte`, `.word -> .4byte`, `.dword/.xword -> .8byte`.
  - Initializes feature availability from `MCSubtargetInfo`.
- `PrefixInfo`: records a pending SVE `movprfx` instruction and validates the immediately following instruction against destructive/predicated prefix rules.
- `AArch64Operand : MCParsedAsmOperand`: tagged union for all parsed operand kinds, including immediates, shifted immediates, condition codes, scalar/vector/matrix registers, vector lists, system registers, barriers, prefetch hints, FP immediates, and SME/SVE-specific operands.
- Register kind enums:
  - `RegKind`: scalar, Neon vector, SVE data/predicate/counter vectors, matrix, lookup table.
  - `MatrixKind`: array/tile/row/column.
  - `RegConstraintEqualityTy`: exact/super/sub-register matching for tied operands.
- `ExtensionMap`: maps `.arch_extension`-style names to AArch64 feature bits, including many architectural extensions such as `sve`, `sve2`, `sme`, `mte`, `pauth`, `bf16`, `fp8`, `gcs`, `tlbid`, etc.
- Generated matcher integration:
  - Includes `AArch64GenAsmMatcher.inc`.
  - Uses `MatchOperandParserImpl` and `MatchInstructionImpl`.

**Dependencies:**
- LLVM MC layer: `MCAsmParser`, `MCTargetAsmParser`, `MCInst`, `MCExpr`, `MCStreamer`, `MCRegisterInfo`, `MCSubtargetInfo`.
- AArch64 target descriptions: register classes, opcode enums, system register tables, addressing helpers, target streamer, instruction descriptors.
- TableGen-generated matcher and diagnostics through `AArch64GenAsmMatcher.inc`.
- AArch64 helper namespaces such as `AArch64_AM`, `AArch64CC`, `AArch64SysReg`, `AArch64DB`, `AArch64PRFM`, `AArch64SVCR`, and related lookup tables.

**Integration role:**
- Acts as the front end for AArch64 assembly in LLVM MC.
- Parses textual operands into `AArch64Operand`s, then relies on generated match tables to select opcodes and build `MCInst`s.
- Performs target-specific rewrites before matching, including aliases such as:
  - `lsl` to `ubfm`
  - `bfc`/`bfi`/`bfxil` and signed/unsigned bitfield aliases to `bfm`/`sbfm`/`ubfm`
  - `ldr reg, =expr` pseudo expansion to `movz` or constant-pool load
  - system aliases like `ic`, `dc`, `at`, `tlbi`, `plbi`, `gic`, `gsb`, `gicr`, `tlbip`
- Emits through `MCStreamer` after match and validation.
- Provides detailed target diagnostics when generated matcher codes report invalid operands, suffixes, features, ranges, registers, or matrix/SVE forms.

**Risks and sharp edges:**
- Several transformations are explicitly marked as “horrible hack”; alias rewriting is sensitive to operand ordering and register width detection.
- `validateInstruction` contains manual semantic validation outside TableGen, so new opcodes/features can require updates in multiple places.
- Some symbolic expression handling intentionally “assumes the best” and defers relocation validation, which can move errors later into fixup/linking stages.
- Parser state around `NextPrefix` is instruction-order sensitive; failure handling must avoid incorrectly carrying a `movprfx` prefix forward.
- Register aliasing and case-insensitive `.req` handling can affect parsing ambiguity across scalar/vector/matrix namespaces.
- ARM64EC register warnings are target-triple dependent and only warn, not reject.
- This chunk ends mid-diagnostic switch, so the complete diagnostic coverage and file tail are not visible here.

**Study notes:**
- Start with `parseInstruction`: it normalizes mnemonics, handles aliases/directives, splits suffix tokens, parses operands, and enforces end-of-statement.
- Then follow `parseOperand`: it is the generic fallback after generated/custom operand parsers, handling brackets, braces, identifiers, immediates, FP zero literals, and `ldr =expr`.
- `AArch64Operand` is central: matcher predicates like `isUImm12Offset`, `isSVEDataVectorRegOfWidth`, `isMatrixRegOperand`, and `isLogicalImm` determine whether TableGen patterns match.
- `matchAndEmitInstruction` is where parsed operands become real instructions; inspect its alias rewrites before assuming a mnemonic maps directly to one opcode.
- `validateInstruction` is the main hand-written semantic gate for unpredictable/invalid combinations after successful table matching.

### Chunk 2: `chunk-5e3f259d3813-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/AArch64AsmParser.cpp`

Partial chunk of LLVM’s AArch64 assembly parser. This section covers directive parsing, target feature mutation, relocation/data expression parsing, registration of the parser, and several custom operand parsers used by the generated asm matcher.

**Purpose**
- Dispatches AArch64-specific assembler directives through `AArch64AsmParser::ParseDirective`.
- Parses architecture/CPU feature controls such as `.arch`, `.cpu`, and `.arch_extension`.
- Emits target-specific pseudo/directive effects through `AArch64TargetStreamer` and generic `MCStreamer`.
- Handles object-format-specific directives:
  - Mach-O: LOH directives.
  - COFF: ARM64 Windows SEH unwind directives.
  - ELF: AArch64 build attributes via `.aeabi_subsection` and `.aeabi_attribute`.
- Implements expression parsing for relocation specifiers, Mach-O `@got`, and pointer-authentication `@AUTH(...)`.
- Registers the parser for AArch64/ARM64 target variants via `LLVMInitializeAArch64AsmParser`.

**Important Symbols And Behavior**
- `ParseDirective(AsmToken DirectiveID)` lowercases directive names and routes to specific parsers. Unknown target-specific directives return `true`, allowing higher-level handling/error behavior.
- `ExpandCryptoAEK(...)` expands legacy `crypto` / `nocrypto` architectural extension aliases into concrete extension names based on architecture generation:
  - Older v8.1-v8.3: `sha2`, `aes`.
  - Newer v8.4+/v9+/v8r: also `sm4`, `sha3`.
- `parseDirectiveArch`:
  - Parses `.arch arch[+ext...]`.
  - Looks up `AArch64::ArchInfo`.
  - Resets default features on a copied `MCSubtargetInfo`.
  - Applies extension enables/disables transitively.
  - Recomputes available features with `ComputeAvailableFeatures`.
  - Emits `.arch` through the target streamer.
- `parseDirectiveCPU` is similar, but starts from CPU name via `AArch64::getArchForCpu` and `STI.setDefaultFeatures(CPU, CPU, "")`.
- `parseDirectiveArchExtension` applies one extension toggle to the current subtarget state.
- `parseDirectiveInst` accepts one or more constant expressions and emits raw instruction words through `emitInst`.
- `.req` / `.unreq` maintain `RegisterReqs`, supporting scalar, NEON, SVE data-vector, and SVE predicate aliases, but rejecting typed vector aliases.
- CFI directives emit compact streamer events:
  - `.cfi_negate_ra_state`
  - `.cfi_negate_ra_state_with_pc`
  - `.cfi_b_key_frame`
  - `.cfi_mte_tagged_frame`
- COFF SEH parsers validate register classes/ranges and offsets before calling `emitARM64WinCFI*`.
- `.seh_save_any_reg*` supports x/fp/lr, d, and q registers with paired/writeback variants and alignment constraints.
- ELF build attribute parsing:
  - `.aeabi_subsection` creates or switches active attribute subsections, validating optionality/type and known subsection constraints.
  - `.aeabi_attribute` validates tag/value compatibility against active subsection type, then emits integer or string attributes.
- `parseDataExpr` supports:
  - `%specifier(expr)` through `parseExprWithSpecifier`.
  - symbol `@got` for Mach-O.
  - `@AUTH(key, discriminator[, addr])` pointer-auth expression wrapping via `AArch64AuthMCExpr`.
- `classifySymbolRef` separates ELF-style `MCSpecifierExpr`, Darwin symbol-ref specifiers, and constant addends.
- `validateTargetOperandClass` extends generated matcher behavior for:
  - Literal `za` as an MPR token.
  - Fixed immediate alias operands like `#0`, `#1`, `#64`, and negative forms.
- Custom parsers include:
  - `tryParseGPRSeqPair`
  - `tryParseSVEDataVector`
  - `tryParseSVEPattern`
  - `tryParseSVEVecLenSpecifier`
  - `tryParseGPR64x8`
  - `tryParseImmRange`
  - `tryParseAdjImm0_63`

**Dependencies**
- LLVM MC layer: `MCAsmParser`, `MCStreamer`, `MCContext`, `MCExpr`, `MCConstantExpr`, `MCSymbolRefExpr`, `MCSpecifierExpr`, `MCBinaryExpr`, `MCSubtargetInfo`.
- AArch64 target tables and generated data:
  - `AArch64::ArchInfo`
  - `ExtensionMap`
  - `AArch64GenAsmMatcher.inc`
  - generated matcher enums like `MCK__HASH_0`.
- AArch64 register metadata:
  - `AArch64MCRegisterClasses`
  - `AArch64::GPR32RegClassID`, `GPR64RegClassID`, SVE/predicate/vector register classes.
- Object-format-specific support:
  - Mach-O LOH APIs.
  - COFF ARM64 WinCFI target streamer methods.
  - ELF attribute subsection APIs and `AArch64BuildAttributes`.

**Integration Role**
- This is a bridge between textual AArch64 assembly and LLVM MC representation.
- It updates parser feature availability dynamically when `.arch`, `.cpu`, or `.arch_extension` appears, affecting subsequent instruction matching.
- It delegates final instruction matching to generated matcher code included from `AArch64GenAsmMatcher.inc`, while providing hand-written parsers for operands too specialized for TableGen alone.
- It emits ABI/object-format metadata needed by linkers, unwinders, debuggers, and platform runtimes.

**Risks And Edge Cases**
- Feature-location diagnostics depend on manual `SMLoc` pointer arithmetic in `incrementLoc`; malformed or unusual spacing in `.arch`/`.cpu` extension strings could make diagnostics fragile.
- `ExpandCryptoAEK` hardcodes architecture generation lists; adding new architecture constants requires keeping this mapping synchronized.
- Several parsers assume constant expressions after parsing, e.g. `tryParseImmRange` casts to `MCConstantExpr` without visible guarding in this chunk.
- `.aeabi_attribute` uses `unsigned(-1)` as a sentinel for absent integer values; valid value handling must avoid ambiguity.
- `.seh_save_any_reg*` embeds detailed register and offset rules; mistakes here directly affect Windows unwind encoding correctness.
- `parseDataExpr` only allows `@` specifiers after symbols except for `auth`; mixed ELF/Darwin specifier handling is intentionally constrained by `classifySymbolRef`.

**Study Notes**
- Read this chunk alongside the generated `AArch64GenAsmMatcher.inc` to understand which operands are TableGen-matched versus hand-parsed.
- For directive behavior, follow calls into `AArch64TargetStreamer`; this parser mostly validates syntax and forwards semantic events.
- For ABI relevance, focus on `.seh_*`, `.aeabi_*`, `.variant_pcs`, CFI directives, and authenticated relocation expression parsing.
- For instruction availability bugs, inspect how `copySTI()`, `setAvailableFeatures()`, and `ComputeAvailableFeatures()` interact after `.arch` and `.cpu`.
