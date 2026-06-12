# Research: sources/llvm-project/lldb/source/Symbol/UnwindTable.cpp

## Purpose
Maintains a per-module/object-file cache of `FuncUnwinders` and lazily discovers all unwind metadata sources available in the module.

## Important APIs/data structures
`UnwindTable` owns cached `CallFrameInfo`, `.eh_frame`, `.debug_frame`, compact unwind, ARM exidx/extab readers, and a map from file address to shared `FuncUnwinders`. `m_scanned_all_unwind_sources` gates one-time initialization.

## Control flow
`Initialize` double-checks the scan flag under a mutex, asks the object file for plugin CFI, then scans sections by type. `GetFuncUnwindersContainingAddress` checks an existing range cache via upper-bound lookup, resolves function/symbol ranges, creates a shared `FuncUnwinders`, and inserts it for every range base. `ModuleWasUpdated` resets the scan flag and drops cached unwinders.

## Dependencies
Depends on `Module`, `ObjectFile`, `SectionList`, `SymbolContext`, `FuncUnwinders`, and unwind-info readers such as `DWARFCallFrameInfo`, `CompactUnwindInfo`, and `ArmUnwindInfo`.

## Integration points
The stack unwinder asks this table for function-specific unwind plans. Object-file plugins and section parsers feed the table, while symbol context supplies fallback function bounds.

## Risks
Lazy initialization must not race with module updates. Range discovery order affects cache coverage. If symbols and unwind metadata both lack bounds, no unwinder is produced.

## Test/build signals
Signals include tests for `.eh_frame`, `.debug_frame`, compact unwind, ARM unwind, module reload/update behavior, and `target modules show-unwind`.
