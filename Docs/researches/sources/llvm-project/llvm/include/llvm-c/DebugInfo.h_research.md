# Research: sources/llvm-project/llvm/include/llvm-c/DebugInfo.h

Source group: `group-006148-a3a94e61d366`
Grouped report: `Docs/researches/groups/group-006148-a3a94e61d366_research.md`

## `sources/llvm-project/llvm/include/llvm-c/DebugInfo.h`
- Purpose: experimental C API for constructing, querying, and attaching DWARF-oriented debug metadata and debug records.
- Important symbols/configuration: `LLVMDIFlags`, `LLVMDWARFSourceLanguage`, `LLVMDWARFEmissionKind`, `LLVMMetadataKind`, `LLVMChecksumKind`, `LLVMDWARFMacinfoRecordType`; `LLVMDebugMetadataVersion()` and module-level debug metadata version querying expose format versioning.
- API shape: centered on `LLVMDIBuilderRef` lifecycle (`LLVMCreateDIBuilder*`, `LLVMDIBuilderFinalize`, `LLVMDisposeDIBuilder`) plus factories for compile units, files, scopes, subprograms, types, variables, expressions, macros, labels, and debug locations.
- Integration role: sits on top of `Core.h` metadata/value APIs to let frontends emit debuggable IR, including both classic metadata attachment and the newer non-instruction debug-record path (`LLVMDIBuilderInsert*Record*`, `LLVMDbgRecordRef` interop from `Core.h`).
- Dependencies: includes `ExternC.h`, `Types.h`, `Visibility.h`; semantically depends on `LLVMModuleRef`, `LLVMValueRef`, `LLVMMetadataRef`, `LLVMBasicBlockRef`, and the new debug-info mode surfaced in `Core.h`.
- Risks: header explicitly says the interface is experimental and not stable; there is an active migration around “new debug format” vs legacy debug intrinsics; many builders require correct finalize ordering and metadata graph management, including temporary nodes and RAUW flows.
- Study notes: separate the API into three tracks when learning it: metadata graph construction, source-location attachment, and variable-location emission. The “new debug format” record insertion APIs are the most change-sensitive area and are only valid when `LLVMIsNewDbgInfoFormat()` is enabled.
