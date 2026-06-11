# Research: sources/llvm-project/llvm/include/llvm/WindowsManifest/WindowsManifestMerger.h

Source group: `group-006248-10661c8c3b9e`
Grouped report: `Docs/researches/groups/group-006248-10661c8c3b9e_research.md`

## `sources/llvm-project/llvm/include/llvm/WindowsManifest/WindowsManifestMerger.h`
- Purpose: public API for merging Windows `.manifest` XML files.
- Important symbols: `windows_manifest::isAvailable`, `WindowsManifestError`, `WindowsManifestMerger`, `merge`, `getMergedManifest`.
- Dependencies/config: uses LLVM `Error`/`ErrorInfo`, `MemoryBuffer`, and hidden pImpl `WindowsManifestMergerImpl`.
- Integration role: utility layer for Windows linking/resource workflows that need mt.exe-compatible manifest merging behavior.
- Risks: merge semantics are intentionally subtle and external-tool-compatible; only opaque error text is exposed here. Empty-manifest behavior is special (`uninitialized vector`/null buffer).
- Study notes: heavy comment explains that behavior was reverse-engineered from `mt.exe`, so compatibility likely matters more than elegance.
