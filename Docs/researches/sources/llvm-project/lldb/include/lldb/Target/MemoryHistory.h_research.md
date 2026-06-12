# Research: sources/llvm-project/lldb/include/lldb/Target/MemoryHistory.h

## Purpose
`MemoryHistory.h` defines the plugin interface for retrieving historical memory-access threads associated with an address.

## Important APIs/Data Structures
`HistoryThreads` is a `std::vector<lldb::ThreadSP>`. `MemoryHistory` derives from `enable_shared_from_this` and `PluginInterface`. It exposes static `FindPlugin(const lldb::ProcessSP process)` and pure virtual `GetHistoryThreads(lldb::addr_t address)`.

## Control Flow
Clients discover a memory-history plugin for a process and query it with an address. The plugin returns synthetic or real thread objects describing historical access information.

## Dependencies
The header depends on `<vector>`, `PluginInterface`, LLDB private declarations, and LLDB type aliases.

## Integration Points
This interface integrates with process plugins and commands or UIs that explain memory history, such as allocation/use-after-free diagnostics when a platform/runtime can provide them.

## Risks
Returned thread objects may be synthetic and should be treated as plugin-provided history rather than live execution state. Unsupported processes may return no plugin. Address history quality depends entirely on the concrete runtime/platform support.

## Test/Build Signals
Tests should cover plugin discovery failure/success and `GetHistoryThreads` output for addresses with and without known history in concrete plugins.
