# Research: sources/llvm-project/lld/MachO/SyntheticSections.h

## Purpose
Declares the Mach-O backend's synthetic output sections, especially hidden `__LINKEDIT` records, lazy/non-lazy binding machinery, Objective-C helper sections, literal/string deduplication sections, chained fixup metadata, and the process-wide `InStruct` registry used by the writer.

## Important APIs/Data Structures
`SyntheticSection` derives from `OutputSection`; `LinkEditSection` adds finalization and raw-size contracts. Major section classes include `MachHeaderSection`, `RebaseSection`, `BindingSection`, `WeakBindingSection`, `LazyBindingSection`, `ExportSection`, `SymtabSection`, `IndirectSymtabSection`, `CodeSignatureSection`, `CStringSection`, `WordLiteralSection`, `ObjCImageInfoSection`, `InitOffsetsSection`, `ObjCMethListSection`, and `ChainedFixupsSection`. `Location`, `BindingEntry`, `BindingsMap`, `SymtabEntry`, `StabsEntry`, and `InStruct` are the main shared data structures.

## Control Flow
The declared classes are populated during symbol and relocation scanning, then finalized after regular section addresses are known. `LinkEditSection::finalizeContents()` materializes dyld opcodes, tries, symbol tables, or fixup tables; `writeTo()` serializes final bytes. `InStruct` owns pointers to all synthetic sections so scanners and writers can coordinate without repeatedly looking them up.

## Dependencies
Includes Mach-O config, input/output section types, target information, writer declarations, export-trie support, LLVM ADTs, Mach-O binary definitions, and math/stream helpers.

## Integration Points
This header is consumed by Mach-O writer, relocation scanners, input-section writers, Objective-C transformations, compact-unwind generation, and load-command construction. `createSyntheticSections()` fills `in`, and later passes consult those pointers for GOT/stub/fixup/symtab decisions.

## Risks
Many classes encode strict platform ABI formats; size, alignment, and ordering mistakes can produce binaries rejected by dyld, codesign, or libstuff. The global `in` registry makes initialization order important. Chained fixups and classic dyld opcodes are mutually exclusive paths that must stay behaviorally aligned.

## Test/Build Signals
Build coverage comes from compiling the Mach-O backend against all declarations. Runtime/test signals come from Mach-O lit tests that inspect load commands, `__LINKEDIT` contents, symbol tables, code signatures, chained fixups, Objective-C stubs, and unwind information.
