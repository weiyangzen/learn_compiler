# Research: sources/llvm-project/llvm/lib/Target/AArch64/SVEInstrFormats.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/SVEInstrFormats.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/SVEInstrFormats.td/chunk-ee77fe6f807c-00001-of-00002_research.md` |
| 2 | 262144-480089 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/SVEInstrFormats.td/chunk-ee77fe6f807c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ee77fe6f807c-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/SVEInstrFormats.td`

This TableGen file defines reusable AArch64 SVE/SVE2/SME instruction formats, operands, instruction-selection patterns, aliases, and pseudo-to-real instruction mappings. The visible chunk is foundational rather than a list of final instruction `defm` instantiations: it supplies the templates used elsewhere to generate encodings, assembler syntax, disassembler behavior, and SelectionDAG lowering for many scalable-vector instructions.

Important symbols and structures:

- `NEONType<VT>` and `SVEType<VT>` encode type conversions between fixed-length NEON vectors, legal scalable SVE vectors, packed scalable forms, half/quarter-length forms, subregister views (`DSub`, `ZSub`), and scalar element types.
- `SDT_AArch64Setcc`, `AArch64setcc_z`, `AArch64setcc_z_oneuse`, `AArch64ptrue`, and related `PatFrag`s define SelectionDAG node shapes used by SVE predicate/setcc patterns.
- Operand classes such as `SVEPatternOperand`, `SVEVecLenSpecifierOperand`, `SVEPrefetchOperand`, `SVELogicalImmOperand`, `SVEPreferredLogicalImmOperand`, `SVEShiftedImmOperand`, and `SVEExactFPImm` connect TableGen operands to parser, printer, renderer, diagnostic, and MC predicate hooks.
- Immediate operands and complex patterns include `sve_pred_enum`, `sve_vec_len_specifier_enum`, `sve_prfop`, `sve_logical_imm*`, `cpy_imm8_opt_lsl_*`, `addsub_imm8_opt_lsl_*`, `SVEAddSubImm*Pat`, `SVECpyDupImm*Pat`, `SVELogicalImm*Pat`, `SVEShiftImm*`, `SVEAllActive`, and `SVEAnyPredicate`.
- Mapping helpers `getSVEPseudoMap`, `SVEPseudo2Instr`, `getSVERevInstr`, `getSVENonRevInstr`, and `SVEInstr2Rev` support lowering from pseudo instructions to architectural instructions and resolving reverse forms such as normal/reversed arithmetic variants.
- Pseudo templates such as `PredTwoOpPseudo`, `PredTwoOpImmPseudo`, `PredThreeOpPseudo`, `UnpredTwoOpImmPseudo`, and `PredOneOpPassthruPseudo` model destructive operands, passthrough operands, and false-lane semantics for later register allocation and expansion.

Instruction-format families visible here cover predicate generation and tests (`ptrue`, `ptrues`, `pfalse`, `ptest`, `pfirst`, `pnext`), predicate counting and element count operations, cross-lane/in-lane permutes, vector select, predicate logical ops, logical immediates, integer/floating arithmetic, complex arithmetic, dot products, widening/narrowing operations, stack/vector-length arithmetic, and compare formats. Each class typically defines fixed encoding bits through `Inst{}` assignments, operand DAGs, asm strings, scheduling placeholders (`Sched<[]>`), side-effect flags, element-size metadata, and sometimes NZCV/VG register use or definition.

Dependencies are mostly LLVM AArch64 TableGen infrastructure and backend C++ hooks referenced by name. The file depends on register operands/classes such as `ZPR8`, `ZPR16`, `ZPR32`, `ZPR64`, `PPR8`, `PPRAny`, `GPR64`, `FPR*asZPR`, subregister names like `zsub`, `dsub`, `sub_32`, and feature predicates such as `HasSVE_or_SME`, `UseScalarIncVL`. Parser/printer/encoder/decoder hooks include `tryParseSVEPattern`, `printSVEPattern`, `DecodeImm8OptLsl`, `getImm8OptLsl`, `DecodeSVELogicalImmInstruction`, `SelectSVEAddSubImm`, `SelectSVECpyDupImm`, and many `Select*` complex-pattern callbacks.

Its integration role is central to the AArch64 backend: these definitions generate assembler/disassembler tables, MC operand validation, instruction encodings, aliases like `mov`, `fmov`, `dupm`, and SelectionDAG patterns that turn IR/intrinsics into SVE machine instructions. The pseudo classes and mapping records also feed later pseudo expansion and destructive-instruction handling.

Risks and sharp edges:

- Encoding fields are hand-specified bit ranges; a one-bit mistake can silently create wrong machine code or disassembler conflicts.
- Pattern complexity and `HasOneUse` guards affect instruction selection priority and can cause missed optimizations or incorrect combines if changed casually.
- False-lane metadata (`FalseLanesZero`, `FalseLanesUndef`, etc.) and tied operand constraints directly affect register allocation and semantics of predicated/destructive instructions.
- Type helper tables must stay aligned with legal scalable vector types; unsupported or wrong packed/subregister mapping can mis-select instructions for half/bfloat/fixed-length vector cases.
- Many assembler operands rely on external parser/printer predicates; TableGen names must match C++ hook implementations exactly.

Study notes: read this file as a template library. Start with the common pattern helpers (`SVE_*_Pat`) and pseudo mappings, then examine one instruction family at a time by following a class from operands, through encoding bits, to multiclass patterns and aliases. Pay special attention to predication mode (`/m` vs `/z`), tied operands, `Uses = [VG]`, `Defs = [NZCV]`, and whether the pattern matches normal IR, intrinsics, all-active predicates, zero passthrough, or undef passthrough.

### Chunk 2: `chunk-ee77fe6f807c-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/SVEInstrFormats.td`

This chunk is a large TableGen format library for AArch64 SVE/SVE2/SME2/SVE2.1 instruction definitions. It defines reusable `class` and `multiclass` templates that encode instruction bit layouts, assembly operands, aliases, SelectionDAG patterns, destructive operand constraints, side-effect flags, and load/store behavior.

Important symbols include instruction-format classes for integer compares, `while*`, FP reductions/comparisons, index generation, predicated and unpredicated shifts, contiguous/gather/scatter memory operations, predicate permutation, first-fault register operations, reductions, `movprfx`, break propagation, SVE2 string/histogram/crypto/BFloat16/matrix/FP8 operations, predicate-as-counter forms, and quadword load/store/permute forms. Most templates emit `_B/_H/_S/_D` variants keyed by element width and use register operand classes such as `ZPR8/16/32/64`, `PPR8/16/32/64`, `PNR*`, `GPR32/64`, and vector-list operands like `Z_s`, `Z_d`, `ZZ_*`.

Dependencies are primarily LLVM TableGen infrastructure and AArch64 backend definitions visible by reference: `I`, `Sched`, `Pat`, `InstAlias`, `Pseudo`, `SVEPseudo2Instr`, `SVE_*_Pat` helpers, register classes, operand types, immediate predicates, SD pattern operators, intrinsic names, `NZCV`, `FFR`, `VG`, `FPMR`, and `FPCR`. The chunk relies heavily on `!cast`, `NAME` concatenation, `REG_SEQUENCE`, subregister names, and complex addressing patterns such as `SelectAddrModeIndexedSVE` and `SelectSVERegRegAddrMode`.

Its integration role is central to AArch64 SVE instruction generation: these templates are meant to be instantiated elsewhere to create concrete instructions, assembler syntax, aliases, disassembler encodings, instruction selection patterns, and pseudo-to-real instruction mappings. Encoding fields are specified directly with `Inst{bit-range}` assignments, so these records feed generated MC, assembler, disassembler, and codegen tables.

Notable configuration/semantics include `mayLoad`, `mayStore`, `mayRaiseFPException`, `hasSideEffects`, `Defs/Uses` for `NZCV`, `FFR`, `VG`, `FPMR`, `FPCR`, `ElementSize`, `isWhile`, `isPTestLike`, `isReMaterializable`, and `DestructiveInstType`. Memory templates distinguish scalar+immediate, scalar+scalar, vector+immediate, vector+scalar, non-temporal, first-fault, spill/fill, gather/scatter, 128-bit/256-bit replicate, and predicate-as-counter addressing forms.

Risks are mostly TableGen correctness risks: bitfield mistakes silently produce wrong encodings; mismatched register classes or operand widths can break assembler/codegen selection; overly broad `Pat` rules can select illegal instructions; missing `Defs/Uses` or side-effect flags can miscompile around `FFR`, `NZCV`, FP state, or memory. Several FP8 templates set `Uses = [FPMR, FPCR]` and `mayLoad = 1`, so scheduler/optimizer behavior depends on those flags being intentional.

Study notes: read each instruction family as a reusable encoding schema plus a set of SelectionDAG lowering rules. Track suffixes `_B/_H/_S/_D`, predicate lane types `nxv*i1`, and vector element types together. Pay special attention to destructive constraints like `$Zdn = $_Zdn`, alias priority values, immediate operand validators, and comments describing pattern rewrites such as `add(step_vector(...), dup(...)) -> index(...)`.
