# Research: sources/llvm-project/llvm/lib/MC/WinCOFFObjectWriter.cpp

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MC/WinCOFFObjectWriter.cpp`
Implements the Windows COFF object serializer and its helper `WinCOFFWriter`. It stages sections/symbols/relocations, assigns section numbers and file offsets, builds the COFF string table, handles bigobj vs standard COFF headers, and finally writes raw sections, relocations, symbols, and strings.

Important structures are `COFFSymbol`, `COFFSection`, `COFFRelocation`, and the writer’s `SectionMap`/`SymbolMap`. Notable behaviors: `defineSection` creates section symbols plus section-definition aux records and optional ARM64 offset labels; `defineSymbol` handles weak externals by creating `ATWeakExternal` aux entries and synthetic defaults; `recordRelocation` folds subtractive expressions into `FixedValue`, converts temp-symbol relocs into section relocs, chooses target-specific relocation types, adjusts REL32 and ARM branch semantics, and emits required MIPS pair relocs; `writeObject` also synthesizes `.llvm_addrsig` and `.llvm.call-graph-profile` contents late.

Integration role is the back-end counterpart to `MCWinCOFFStreamer`. Risks/study notes: there is special handling for DWO vs non-DWO writers, ARM64 offset-label generation exists specifically to keep ADRP-like relocs in range, associative COMDAT ordering avoids known MSVC linker issues, and `isSymbolRefDifferenceFullyResolvedImpl` intentionally refuses to resolve function-to-function references because linker features such as `/INCREMENTAL` and `/GUARD:CF` depend on relocations surviving.
