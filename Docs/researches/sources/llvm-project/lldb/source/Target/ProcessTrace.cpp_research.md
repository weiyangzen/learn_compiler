# Research: sources/llvm-project/lldb/source/Target/ProcessTrace.cpp

## Purpose
`ProcessTrace.cpp` implements LLDB's `ProcessTrace` plugin, a post-mortem process implementation for trace-backed debugging sessions. It presents recorded process state as an attached, stopped process and reads memory from the target's file cache instead of live inferior memory.

## Important APIs and Data Structures
- `LLDB_PLUGIN_DEFINE(ProcessTrace)` wires this class into LLDB's plugin infrastructure.
- `ProcessTrace::CreateInstance` rejects connect-mode use and creates a `ProcessTrace` from the target, listener, and optional trace/core file.
- `ProcessTrace::DidAttach` initializes the stopped private-state model used to inspect trace data.
- `ProcessTrace::ReadMemory` applies ABI address fixups and delegates directly to `DoReadMemory`.
- `ProcessTrace::DoReadMemory` resolves a load address into an `Address` and reads bytes from `Target::ReadMemoryFromFileCache`.
- `GetProcessInfo` fills `ProcessInstanceInfo` with the synthetic process id, architecture, and executable module.

## Control Flow
Initialization registers the plugin through `PluginManager::RegisterPlugin`; termination unregisters the factory. Creation is allowed only when the plugin was explicitly selected and LLDB is not trying to connect to a live process. On attach, the process hijacks events, disables JIT, starts the private state thread in a stopped state, emits a stopped state transition, waits for that stop, restores event routing, and then lets `Process::DidAttach` finish common setup. Thread-list updates are a no-op because trace sessions populate thread state through other mechanisms. Memory reads avoid the normal `Process` memory cache, resolve the requested load address through the target, and read from object/file-backed cached contents.

## Dependencies
- `PostMortemProcess` and `Process` provide lifecycle, event, and private-state behavior.
- `PluginManager` provides registration and factory lookup.
- `Target`, `Module`, `ABI`, and `SectionLoadList` provide architecture, executable, address normalization, and load-address resolution.
- `LLDBLog`/`Log` provide diagnostics when the private-state thread cannot start.

## Integration Points
- The plugin is selected through LLDB's process plugin registry.
- `Target::GetExecutableModule` and `Target::ReadMemoryFromFileCache` connect trace-process state to existing target/module abstractions.
- ABI plugins influence memory access by canonicalizing addresses before file-cache lookup.
- LLDB's event system is integrated through `HijackProcessEvents`, `WaitForProcessToStop`, and `RestoreProcessEvents`.

## Risks
- `DoUpdateThreadList` always returns false, so callers relying on normal process refresh mechanics must ensure trace-specific thread population happens elsewhere.
- Memory reads are only as complete as the target file cache and section load data; missing modules or unmapped addresses will not fall back to live process memory.
- `DidAttach` depends on private-state thread startup; failure is logged but leaves a partially attached object.
- The synthetic stopped transition is deliberately artificial and can be surprising to code expecting live-process stop reasons.

## Test/Build Signals
- Build coverage should compile this plugin with `ProcessTrace.h`, `PostMortemProcess`, and plugin registration symbols.
- Useful tests attach/open a trace process, verify it reports architecture/executable metadata, and confirm memory reads resolve through target file cache.
- Negative tests should cover `CreateInstance(..., can_connect=true)` returning null and missing file-cache data producing read errors.
