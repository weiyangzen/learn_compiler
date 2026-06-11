# Research: sources/llvm-project/clang/lib/InstallAPI/DirectoryScanner.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/InstallAPI/DirectoryScanner.cpp`
- Purpose: scans filesystem layouts for frameworks or unwrapped libraries and collects header files into `Library` structures.
- Important symbols/configuration: top-level `scan`, `scanForFrameworks`, `scanForUnwrappedLibraries`, recursive `scanHeaders`, and helpers for multiple frameworks, subframeworks, and versioned frameworks. It recognizes frameworks by `.framework` suffix, distinguishes public/private headers by directory name, and marks `Kernel.framework` / `IOKit.framework` as `IsUnwrappedDylib`.
- Dependencies: `DirectoryScanner.h`, `FileManager`, LLVM VFS/filesystem/path helpers, and InstallAPI `Library` / `HeaderFile` helpers like `isHeaderFile` and `createIncludeHeaderName`.
- Integration role: this is the filesystem discovery layer feeding header inventories into InstallAPI parsing and symbol extraction.
- Risks/study notes: symlinks are skipped aggressively, VFS symlink detection is called out as limited, and versioned frameworks are currently treated as separate independent frameworks. Directory-name matching uses `contains`, which is permissive and could match unexpected paths.
