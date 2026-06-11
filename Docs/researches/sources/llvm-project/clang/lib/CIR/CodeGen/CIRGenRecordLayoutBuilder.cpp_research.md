# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenRecordLayoutBuilder.cpp

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenRecordLayoutBuilder.cpp`
- Purpose: computes `CIRGenRecordLayout` from Clang `ASTRecordLayout`, including fields, bases, padding, packedness, union storage, and volatile bitfield rules.
- Important symbols:
  - Internal `CIRRecordLowering` accumulates `MemberInfo` records, then emits final `fieldTypes`, maps, and flags.
  - `accumulateFields`, `accumulateBitFields`, `accumulateBases`, `accumulateVBases`, `accumulateVPtrs` gather layout pieces.
  - `determinePacked`, `insertPadding`, `calculateZeroInit`, `computeVolatileBitfields`, `lowerUnion`, `fillOutputFields` finalize representation.
  - `CIRGenTypes::computeRecordLayout` drives complete-object and optional base-subobject layout creation, then emits module-level `cir.record_layouts` metadata.
- Dependencies: `CIRGenTypes`, `CIRGenModule`, AST record layout APIs, CIR attrs/types/data layout, target ABI queries.
- Integration role: this is the main ABI-sensitive record lowering engine for CIR; many other subsystems depend on the resulting field index maps and bitfield descriptors being stable.
- Risks:
  - Many target/ABI corners are handled manually: Microsoft discrete bitfields, AAPCS volatile bitfields, overlapping virtual bases, packed/nonpacked agreement.
  - Multiple NYI exits remain, including some bitfield storage cases, cheap unaligned access handling, `hasOwnVBPtr`, and assorted missing features.
  - Base-subobject and complete-object layouts must keep field numbering compatible; the code asserts this but bugs here would be severe.
- Study notes: the best reading order is `lower()` -> accumulation helpers -> `determinePacked`/`insertPadding` -> `fillOutputFields`, then `computeRecordLayout` for how the lowering object is consumed.
