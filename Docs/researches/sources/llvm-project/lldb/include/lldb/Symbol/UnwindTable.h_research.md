# Research: sources/llvm-project/lldb/include/lldb/Symbol/UnwindTable.h

## Purpose
`UnwindTable.h` declares the per-module/object cache of unwind information. It lazily discovers unwind sources and maps function start addresses to `FuncUnwinders`.

## Important APIs and Data Structures
`lldb_private::UnwindTable` owns a `Module &`, a map from file address to `FuncUnwindersSP`, an atomic `m_scanned_all_unwind_sources`, a mutex, and unique pointers for object-file unwind info, `.eh_frame`, `.debug_frame`, compact unwind, and ARM unwind sources.

Public APIs retrieve source parsers (`GetObjectFileUnwindInfo`, `GetEHFrameInfo`, `GetDebugFrameInfo`, `GetCompactUnwindInfo`, `GetArmUnwindInfo`), the module symbol file, cached or uncached function unwinders for an address/context, assembly-emulation permission, architecture, and module-update invalidation.

## Control Flow
The table initializes lazily when a source or function unwinder is requested. It scans object and symbol files for available unwind sources, caches source parser objects, and creates/reuses `FuncUnwinders` for address ranges derived from the queried address and `SymbolContext`. `GetUncachedFuncUnwindersContainingAddress` deliberately bypasses cache insertion for diagnostic commands. `ModuleWasUpdated` marks sources stale so new object/symbol data can be seen.

## Dependencies
The header depends on LLDB private declarations, atomics, maps, mutexes, and optional values. It references unwind source classes (`CallFrameInfo`, `DWARFCallFrameInfo`, `CompactUnwindInfo`, `ArmUnwindInfo`), `Module`, `Address`, `SymbolContext`, and architecture types.

## Integration Points
`UnwindTable` is owned by module/object-file infrastructure and feeds stack unwinding through `FuncUnwinders`. It integrates with `ObjectFile::CreateCallFrameInfo`, `SymbolFile::GetUnwindPlan`, architecture defaults, and module update events.

## Risks
Lazy scanning must be synchronized so multiple threads do not create duplicate source parsers or function unwinders. Cached unwinders may become stale after module updates unless invalidation is correct. Address-range derivation depends on accurate symbols/functions. Assembly emulation must be disabled when object files cannot provide reliable function starts.

## Test/Build Signals
Tests should cover lazy source discovery, cache reuse, uncached retrieval, module-update rescanning, assembly-emulation permission, architecture reporting, and concurrent access to the same address. Build signals include compatibility with all unwind source class declarations.
