# Research: sources/llvm-project/lldb/source/Host/macosx/objcxx/MemoryMonitorMacOSX.mm

## Purpose
Implements macOS memory-pressure monitoring for LLDB using Grand Central Dispatch memory-pressure sources.

## Important APIs/Data Structures
- `MemoryMonitorMacOSX` derives from `MemoryMonitor`.
- `Start()` creates a `DISPATCH_SOURCE_TYPE_MEMORYPRESSURE` source for warning and critical levels.
- `Stop()` cancels and releases the dispatch source.
- `MemoryMonitor::Create` constructs the macOS implementation.

## Control Flow
Starting creates the dispatch source on a global queue, installs an event handler that checks warning/critical flags and invokes `m_callback`, then activates the source. Stopping cancels and releases the source if present.

## Dependencies
Depends on `lldb/Host/MemoryMonitor.h` and `<dispatch/dispatch.h>`.

## Integration Points
Used by LLDB components that want a host callback under memory pressure, likely to trim caches or reduce memory use.

## Risks
`m_memory_pressure_source` is not visibly initialized in the class definition, so correctness depends on construction or zero-initialization assumptions. Callbacks run on a global dispatch queue and must be thread-safe. Stop does not null the source after release.

## Test/Build Signals
macOS builds should link dispatch. Tests can at least verify create/start/stop lifecycle without crash; real memory-pressure event delivery is usually an integration or system test.
