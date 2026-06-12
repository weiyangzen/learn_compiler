# Research: sources/llvm-project/lld/MachO/DriverUtils.cpp

## Purpose
Implements support utilities for the Mach-O driver: option-table construction, response-file reproduction, path rewriting, dylib resolution/loading, syslibroot search, file modification times, archive load diagnostics, and dependency-info emission.

## Important APIs and Data Structures
Defines generated option string/prefix tables and `optInfo[]`, implements `MachOOptTable`, and owns the static `loadedDylibs` cache. Important functions include `handleColorDiagnostics()`, `createResponseFile()`, `resolveDylibPath()`, `loadDylib()`, `findPathCombination()`, `rerootPath()`, `getModTime()`, `printArchiveMemberLoad()`, and `DependencyTracker::write()`.

## Control Flow
`MachOOptTable::parse()` expands `@response` files, parses args, sets warning behavior, handles color diagnostics, and reports unknown options with suggestions. Reproduction rewrites input, output, library, framework, and sectcreate paths into a response file. Dylib resolution prefers `.tbd` over `.dylib`. `loadDylib()` checks the cache by path and realpath, creates `DylibFile` from TAPI or Mach-O input, recursively parses reexports, enforces allowable clients for explicit links, and caches symlink targets.

## Dependencies
Uses `Config.h`, `Driver.h`, `InputFiles.h`, common argument and reproduction helpers, LLVM option APIs, LTO cache policy support, filesystem/path helpers, and LLVM TextAPI readers.

## Integration Points
`Driver.cpp` calls these utilities while parsing arguments, loading libraries/frameworks, creating reproducer tarballs, resolving syslibroot paths, and writing dependency info. Dylib-file parsing can call back into `loadDylib()` for reexports.

## Risks
Recursive dylib loading can invalidate DenseMap references; the implementation copies cached pointers after recursive calls. Path rewriting must avoid incorrectly relocating syslibroot-contained absolute paths. `resolveDylibPath()` currently does not compare `.tbd` and `.dylib` consistency. Dependency info silently disables itself for unwritable targets.

## Test and Build Signals
Tests should cover unknown option suggestions, color diagnostics, `--reproduce`, `.tbd` preference, framework symlink caching, allowable-client errors, syslibroot rerooting, `ZERO_AR_DATE`/mtime behavior through the driver, and dependency-info binary contents.
