# Research: sources/llvm-project/lldb/source/Symbol/SymbolLocator.cpp

## Purpose
`SymbolLocator.cpp` implements asynchronous or foreground symbol-file download by UUID. It deduplicates lookup requests, delegates download to plugin infrastructure, and reports symbol changes to debuggers when a download succeeds.

## Important APIs/Data Structures
- `SymbolLocator::DownloadSymbolFileAsync(const UUID &uuid)` is the only implemented API.
- Static `llvm::SmallSet<UUID, 8> g_seen_uuids` prevents repeated downloads for the same UUID.
- Static `std::mutex g_mutex` protects the seen set.
- `ModuleSpec` carries the UUID into `PluginManager::DownloadObjectAndSymbolFile`.

## Control Flow
The method builds a `lookup` closure. The closure locks the seen set, returns if the UUID was already requested, inserts otherwise, then creates a `ModuleSpec` with that UUID. It calls `PluginManager::DownloadObjectAndSymbolFile` with forced lookup and executable copying enabled. If the plugin call succeeds and `Status` is not failed, it calls `Debugger::ReportSymbolChange`.

The global `symbol-auto-download` setting chooses between no action, scheduling the closure on `Debugger::GetThreadPool()`, or running it synchronously in the caller.

## Dependencies
The file depends on `SymbolLocator.h`, `Debugger`, `PluginManager`, `Host`, LLVM `SmallSet`, and LLVM `ThreadPool`.

## Integration Points
Download policy comes from `ModuleList::GetGlobalModuleListProperties().GetSymbolAutoDownload()`. Actual retrieval is delegated to plugin-manager download providers. Debugger notification is the outward signal that newly available symbols may affect loaded modules.

## Risks
- The dedupe set is process-global and never cleared, so a failed lookup prevents retry for that UUID in the same process.
- Foreground mode runs network or filesystem plugin work synchronously.
- Background mode captures by value and reports changes from a thread-pool task; notification consumers must be thread-safe.
- The closure ignores plugin failure and status failure without logging here.

## Test/Build Signals
Tests should cover off/background/foreground policy, UUID deduplication, successful debugger notification, no notification on plugin or status failure, and thread-safety around concurrent duplicate requests. Build signals include changes to plugin download signatures or global module-list properties.
