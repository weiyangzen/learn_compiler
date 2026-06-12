# Research: sources/llvm-project/lldb/include/lldb/Target/OperatingSystem.h

## Purpose
`OperatingSystem.h` defines the plugin interface for halted OS helpers, commonly used in kernel or low-level debugging to discover OS-managed objects such as threads.

## Important APIs/Data Structures
`OperatingSystem` derives from `PluginInterface` and stores `Process *m_process`. It provides static `FindPlugin(Process *, const char *plugin_name)`. Concrete plugins implement `UpdateThreadList`, `ThreadWasSelected`, `CreateRegisterContextForThread`, `CreateThreadStopReason`, and `DoesPluginReportAllThreads`. Optional methods include `CreateThread` and `IsOperatingSystemPluginThread`.

## Control Flow
When loaded for a process, the plugin updates LLDB's thread list by combining old, real, and new thread lists. It can synthesize register contexts and stop reasons for OS-provided threads. Selection notifications let the plugin update thread-specific state.

## Dependencies
The header depends on `PluginInterface` and LLDB private declarations.

## Integration Points
Operating-system plugins are loaded via process/dynamic-loader paths and integrate with thread lists, register contexts, stop reasons, and kernel/JTAG-style debugging sessions.

## Risks
Plugins may either report all threads or augment real process threads; `DoesPluginReportAllThreads` must accurately describe this. Synthetic thread contexts can become stale if the OS data changes. The process pointer is raw and lifetime-coupled.

## Test/Build Signals
Tests should cover plugin discovery, synthetic thread creation, thread-list reconciliation, register context creation from OS data addresses, stop reason creation, and selected-thread notification.
