# Research: sources/llvm-project/lldb/source/Plugins/MemoryHistory/asan/MemoryHistoryASan.h

## Purpose
This header declares the ASan memory-history plugin interface.

## Important APIs/data structures
`MemoryHistoryASan` derives from `lldb_private::MemoryHistory`. It exposes static plugin lifecycle methods, `CreateInstance`, `GetPluginNameStatic`, `GetPluginName`, and overrides `GetHistoryThreads`. It stores a weak process pointer `m_process_wp`.

## Control flow
The constructor is private so plugin creation flows through `CreateInstance`, which can validate ASan availability before constructing. Consumers call `GetHistoryThreads(address)` after LLDB selects this provider.

## Dependencies
The header depends on `MemoryHistory`, `Process`, `ABI`, and LLDB private declarations.

## Integration points
The class plugs into `PluginManager` through its implementation file and into LLDB's memory-history service through the `MemoryHistory` base class.

## Risks
The weak process pointer avoids cycles but means requests after process teardown return no history. The header makes no ASan-specific data model public, so implementation and tests must validate expression-result structure internally.

## Test/build signals
Compilation validates override signatures against `MemoryHistory`. Functional validation requires an ASan-enabled process and checks that `GetHistoryThreads` returns allocation/free history when runtime helpers are available.
