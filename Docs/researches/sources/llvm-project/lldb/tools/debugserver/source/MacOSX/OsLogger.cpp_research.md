# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/OsLogger.cpp

## Purpose
`OsLogger.cpp` adapts debugserver's `DNBLog` callback interface to Apple's unified logging system when `LLDB_USE_OS_LOG` is enabled and the SDK supports `os_log`.

## Important APIs and Data Structures
The key implementation is the internal `DarwinLogCallback(void *baton, uint32_t flags, const char *format, va_list args)`. It lazily creates a static `os_log_t` with subsystem `com.apple.dt.lldb` and category `debugserver`, maps DNB log flags to `os_log_type_t`, formats messages into a fixed 256-byte buffer, and emits them with `os_log_with_type`. `OsLogger::GetLogFunction` returns this callback or `nullptr`.

## Control Flow
Compilation is gated by `LLDB_USE_OS_LOG` and `__MAC_OS_X_VERSION_MAX_ALLOWED >= 101200`. In the enabled path, null format strings are ignored, the logger is created on first use, severity is selected from fatal/error/warning/verbose/default flags, and the formatted message is logged as public text. In the disabled path, `GetLogFunction` returns `nullptr` so the caller can avoid OS-log registration.

## Dependencies
The file depends on `<Availability.h>`, `<os/log.h>` in the enabled branch, and debugserver's `DNBDefs.h`/`DNBLog.h` callback and flag definitions.

## Integration Points
`DNBLogSetLogCallback` can register the function returned by `OsLogger::GetLogFunction`. This connects debugserver internal logging to Console/unified logging on supported Darwin systems.

## Risks
Messages are truncated to 256 bytes. `os_log` requires static format strings, so dynamic DNB messages are preformatted into a buffer and logged through `"%{public}s"`, making all emitted text public. Lazy initialization of the function-local static logger is simple but the `if (!g_logger)` guard is not explicitly synchronized beyond C++ static storage behavior for the variable itself.

## Test and Build Signals
Build should be checked with `LLDB_USE_OS_LOG` both enabled and disabled, and against SDKs before/after macOS 10.12 availability. Runtime signals are callback registration, severity mapping, truncation behavior, and absence of logging when `GetLogFunction` returns `nullptr`.
