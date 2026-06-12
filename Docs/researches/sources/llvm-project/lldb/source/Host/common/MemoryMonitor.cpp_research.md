# Research: sources/llvm-project/lldb/source/Host/common/MemoryMonitor.cpp

## Purpose
`MemoryMonitor.cpp` implements platform-specific low-memory monitors for LLDB. It creates background threads that invoke a callback when Linux pressure stall information or Windows memory notifications indicate low memory.

## Important APIs and Data Structures
`MemoryMonitor::Create` returns `MemoryMonitorLinux`, `MemoryMonitorWindows`, or `nullptr` depending on platform. Linux uses `m_stop_fd` eventfd and a `HostThread`; Windows uses an atomic `m_done`, a timeout constant, and a `HostThread`.

## Control Flow
On Linux, construction creates a nonblocking eventfd. `Start` launches `MonitorThread`. The monitor opens `/proc/pressure/memory`, writes a PSI trigger for a 200ms stall in a 2s window, then polls both pressure and stop fds. On pressure, it calls `IsLowMemory`, which parses `/proc/meminfo` for `MemTotal` and `MemAvailable` and treats less than 20 percent available memory as low. `Stop` writes to the eventfd and joins. On Windows, the monitor waits on `CreateMemoryResourceNotification(LowMemoryResourceNotification)` with periodic timeout and calls the callback on notification until stopped.

## Dependencies
The file depends on `MemoryMonitor`, `HostThread`, `ThreadLauncher`, LLDB logging, LLVM scope exit and error utilities, Linux `/proc` helpers, `poll`, `eventfd`, and Windows memory APIs.

## Integration Points
Debugger components can create a memory monitor to trigger cleanup or diagnostic behavior under memory pressure. Thread creation and logging use common host abstractions.

## Risks
The Linux monitor appears to compute `pressure_revents` from `pfds[stop_idx].revents` instead of `pfds[pressure_idx].revents`, which can prevent pressure callbacks from firing as intended. Linux support depends on `/proc/pressure/memory`, writeable PSI triggers, and `/proc/meminfo`. Destructors join threads, so a blocked monitor must be stoppable. Windows checks notification state only every second.

## Test/Build Signals
Build signals are `__linux__`, `_WIN32`, and non-Apple fallback behavior. Tests should mock or integration-test low-memory detection, stop behavior, failed eventfd/thread creation logging, missing PSI files, meminfo parsing, and callback invocation.
