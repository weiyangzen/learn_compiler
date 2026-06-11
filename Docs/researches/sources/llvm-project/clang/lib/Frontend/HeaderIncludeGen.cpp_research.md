# Research: sources/llvm-project/clang/lib/Frontend/HeaderIncludeGen.cpp

Source group: `group-004917-d7a2fa3c8cef`
Grouped report: `Docs/researches/groups/group-004917-d7a2fa3c8cef_research.md`

## `sources/llvm-project/clang/lib/Frontend/HeaderIncludeGen.cpp`
- Purpose: emits header/include usage reports from preprocessor callbacks, either as textual include traces or JSON dependency summaries.
- Important symbols: `AttachHeaderIncludeGen` selects callback type from `DependencyOutputOptions`; `HeaderIncludesCallback` prints depth-aware textual includes; `HeaderIncludesJSONCallback` records system headers reachable from non-system files; `HeaderIncludesDirectPerFileCallback` records direct includes/imports per non-system source file.
- Dependencies: `PPCallbacks`, `SourceManager`, `HeaderSearch`, `DependencyOutputOptions`, and `llvm::json::OStream`.
- Integration role: this plugs into the preprocessor to support `-H`/`/showIncludes`-style output and machine-readable dependency reports without changing compilation semantics.
- Risks and study notes: the JSON modes have different filtering semantics, especially `HIFIL_Only_Direct_System` vs `HIFIL_Direct_Per_File`; direct-per-file output preserves duplicates/order from callback arrival; textual output treats predefines specially and uses append mode when writing to a file.
