# Research: sources/llvm-project/llvm/lib/ObjCopy/ELF/ELFObjcopy.cpp

Source group: `group-006365-e54099ea5cc3`
Grouped report: `Docs/researches/groups/group-006365-e54099ea5cc3_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/ELF/ELFObjcopy.cpp`
- Purpose: top-level ELF `objcopy` orchestration. It maps `CommonConfig`/`ELFConfig` options onto an in-memory `Object`, then selects the correct writer (`ELFWriter`, `BinaryWriter`, `IHexWriter`, `SRECWriter`) and output ELF class/endianness.
- Important symbols/config:
  - Section filtering helpers: `isDebugSection`, `isDWOSection`, `onlyKeepDWOPred`.
  - Flag/type mutation: `getNewShfFlags`, `getSectionFlagsPreserveMask`, `setSectionType`, `setSectionFlagsAndType`.
  - Symbol policy: `updateAndRemoveSymbols` applies localization/globalization/weakening/renaming/prefixing and then removes by config-driven predicates.
  - Section policy: `replaceAndRemoveSections` builds a composed removal predicate where “keep” rules override prior removes.
  - Note handling: `removeNotes`, `verifyNoteSection`, `RemoveNoteDetail`.
  - Main pipeline: `handleArgs`, then `writeOutput`, then `executeObjcopyOn*`.
- Dependencies/integration:
  - Depends directly on the ELF object model in `ELFObject.h/.cpp`.
  - Uses `CommonConfig` and `ELFConfig` as the source of almost all behavior.
  - Relies on `Object::removeSections`, `replaceSections`, `updateSection`, `compressOrDecompressSections`, and symbol-table mutation hooks.
- ABI/binary-tooling details:
  - Preserves ARM/AArch64 mapping symbols for relocatable files via `isRequiredByABISymbol`.
  - Handles ELF note payload validation/removal and special-case `SHT_NOBITS` to `SHT_PROGBITS` promotion.
  - Output ELF type is inferred either from the input binary or requested machine info.
- Risks:
  - Section-in-segment content is treated as constrained: compression/decompression and note removal reject such sections.
  - Option interactions are subtle; correctness depends on the composed predicate order in `replaceAndRemoveSections`.
  - Address adjustments defend against overflow/underflow, but only where explicitly checked.
- Study notes:
  - `handleArgs` is the control-flow center worth tracing first.
  - Keep/remove semantics are intentionally “keep beats remove”; that design explains the repeated predicate wrapping.
  - Symbol stripping is split into “mutate first, mark references, then remove”, which is important for relocations/groups.
