# Research: sources/llvm-project/clang/include/clang/Basic/OpenACCKinds.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OpenACCKinds.h`
- Defines OpenACC directive/clause/operator enums plus printing and classification helpers.
- Important symbols:
  - `OpenACCDirectiveKind`, with helpers `isOpenACCComputeDirectiveKind`, `isOpenACCCombinedDirectiveKind`, `isOpenACCDataDirectiveKind`.
  - `OpenACCAtomicKind`, `OpenACCClauseKind`, `OpenACCDefaultClauseKind`, `OpenACCReductionOperator`, `OpenACCGangKind`, `OpenACCModifierKind`.
  - Stream/diagnostic printers for all major enums.
  - `OpenACCModifierKind` is a bitmask enum with helper `isOpenACCModifierBitSet`.
- Dependencies/configuration:
  - Uses Clang diagnostics streaming support, LLVM bitmask utilities, and `llvm_unreachable`.
- Integration role:
  - Shared enum vocabulary for parser, diagnostics, and likely MLIR/OpenACC lowering boundaries.
  - Comments encode directive/clause applicability rules inline.
- Risks:
  - Clause enum includes alias spellings and a `Shortloop` placeholder that “shouldn’t be generated”; consumers must handle those carefully.
  - Printer switches must stay exhaustive with enum evolution.
- Study notes:
  - The comments on each clause are a compact semantic map of where the clause is permitted.
