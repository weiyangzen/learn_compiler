# Research: sources/llvm-project/llvm/lib/Support/VirtualFileSystem.cpp

Source group: `group-006392-6ce86104e804`
Grouped report: `Docs/researches/groups/group-006392-6ce86104e804_research.md`

## `sources/llvm-project/llvm/lib/Support/VirtualFileSystem.cpp`
- Purpose: implements LLVM’s VFS stack end to end: `Status`, `FileSystem` defaults, `RealFileSystem`, `OverlayFileSystem`, `InMemoryFileSystem`, `RedirectingFileSystem`, YAML overlay parsing/writing, recursive iterators, and tracing/debug printing.
- Important symbols/config: `RealFile`/`RealFileSystem` wrap `sys::fs`; `OverlayFileSystem` searches overlays in reverse insertion order and syncs CWD; in-memory nodes split into file/dir/hardlink/symlink with hash-derived `UniqueID`; `RedirectingFileSystem` supports `RedirectOnly`/`Fallthrough`/`Fallback`, `UseExternalNames`, `overlay-relative`, `root-relative`, and YAML `roots`.
- Dependencies/integration/risks/study notes: tightly coupled to `llvm::sys::fs`, `MemoryBuffer`, `path`, `YAMLParser`, and `IOSandbox`; many real-FS operations explicitly disable the sandbox; visible FIXME/risk areas include symlinks crossing file systems, complex path-style canonicalization, recursion/limits in symlink lookup, and YAML validity rules that reject duplicate/missing/unknown keys.
