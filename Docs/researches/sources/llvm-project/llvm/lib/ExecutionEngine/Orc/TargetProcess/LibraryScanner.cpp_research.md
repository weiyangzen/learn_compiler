# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/LibraryScanner.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TargetProcess/LibraryScanner.cpp`
Purpose: discovers shared libraries, canonicalizes paths, validates compatible object files, extracts dependency metadata, and recursively scans dependency trees. Important areas are `ObjectFileLoader`, `DylibPathValidator`, `DylibResolverImpl`, `PathResolver::realpathCached`, `LibraryScanHelper`, dependency parsers for Mach-O/ELF, and `LibraryScanner::handleLibrary` / `scanBaseDir` / `scanNext`. Dependencies are broad: filesystem/path APIs, object readers for ELF/Mach-O/COFF, host triple detection, path caches, search-path substitution, and library-manager state. Risks/study notes: this file is heuristic-heavy, platform-branchy, and stateful; top-level PIEs are skipped, COFF dependency parsing is TODO, and canonicalization/symlink caching behavior is central for avoiding duplicate scans or bad dependency expansion.
