# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/CodeViewDebug.cpp

Source group: `group-006270-9b65b0e1e917`
Grouped report: `Docs/researches/groups/group-006270-9b65b0e1e917_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/CodeViewDebug.cpp`
- Purpose: main CodeView backend for LLVM `AsmPrinter`; translates LLVM debug metadata plus `MachineFunction` state into COFF CodeView sections (`.debug$S`, `.debug$T`, `.debug$H`) and symbol/type records.
- Important symbols:
  - `CVMCAdapter`: bridges `CodeViewRecordStreamer` APIs onto `MCStreamer`.
  - `mapArchToCVCPUType`, `MapDWARFLanguageToCVLang`: normalize LLVM target/language enums into CodeView enums.
  - File/inline tracking: `getFullFilepath`, `maybeRecordFile`, `getInlineSite`, `maybeRecordLocation`.
  - Type lowering: `getTypeIndex`, `getCompleteTypeIndex`, `lowerType*`, `lowerRecordFieldList`, `emitDeferredCompleteTypes`.
  - Function/global emission: `emitDebugInfoForFunction`, `emitDebugInfoForGlobals`, `emitBuildInfo`, `emitTypeInformation`, `emitTypeGlobalHashes`.
  - Variable/range handling: `collectVariableInfo*`, `calculateRanges`, `emitLocalVariable`, lexical block and jump-table emitters.
- Dependencies:
  - Heavily depends on LLVM IR debug metadata (`DI*`), CodeGen structures (`MachineFunction`, `LexicalScopes`, `MachineFrameInfo`, `DbgValueHistoryMap`), and MC/COFF emission APIs.
  - Uses `GlobalTypeTableBuilder` as the central CodeView type stream accumulator.
- Integration role:
  - Sits on top of `DebugHandlerBase` lifecycle hooks: module begin/end, function begin/end, per-instruction line capture.
  - Emits both symbolic records (`S_*`) and type records (`LF_*`), plus CodeView-specific assembler directives such as `.cv_file`, `.cv_loc`, `.cv_linetable`.
- Risks / edge cases visible here:
  - Unknown architectures and malformed unnamed recursive record types call `report_fatal_error`.
  - Several unsupported cases are silently dropped: scalable frame offsets, unsupported registers, complex `DIExpression`s, multi-range lexical blocks, some UDT scoping cases, non-byte-aligned fragments.
  - Path canonicalization is textual for Windows-style paths and can only do best-effort normalization.
  - Record-size limits are managed by truncation for symbol names, but some FIXME paths still mention possible overflow.
- Study notes:
  - Best reading order is lifecycle-first: `beginModule` -> `beginFunctionImpl`/`beginInstruction`/`endFunctionImpl` -> `endModule`.
  - Then study type lowering separately; it is effectively a DWARF-DI-to-CodeView type compiler with caching for forward/complete record forms.
  - Jump-table, hotpatch, inlinee-lines, heap-allocation-site support are notable CodeView-specific extensions beyond basic line/local/global debug info.
