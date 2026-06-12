# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_win.cpp

## Purpose
Implements the Windows platform layer shared by sanitizer runtimes, covering virtual memory, files, module enumeration, process/runtime metadata, timing, low-level synchronization, exception classification, stack/TLS queries, and many libc-like platform shims.

## Important APIs/Data Structures
- Memory APIs: `MmapOrDie`, `UnmapOrDie`, `MmapAlignedOrDieOnFatalError`, `MmapFixed*`, `ReservedAddressRange::*`, `MemoryRangeIsAvailable`, `MapDynamicShadow`.
- Process and module utilities: `internal_getpid`, `DumpProcessMap`, `ListOfModules::init`, `ReadBinaryName`, `GetRSS`, `GetNumberOfCPUs`.
- File/reporting APIs: `OpenFile`, `ReadFromFile`, `WriteToFile`, `ReportFile::Write`.
- Windows exception support: `IsHandledDeadlyException`, `SignalContext::*`.
- Synchronization helpers: `FutexWait`, `FutexWake`.
- Local structures: `EnvVariable`, `ModuleInfo`, queued atexit state, module/range management objects inherited from sanitizer common headers.

## Control Flow
The file is a large collection of platform entry points rather than a single pipeline. Memory mapping functions translate sanitizer allocation intents into `VirtualAlloc`/`VirtualFree` calls, with extra alignment/retry logic and Windows-specific shadow reservation behavior. Module enumeration walks loaded DLLs with `EnumProcessModules`, normalizes paths to UTF-8, computes preferred-base adjustments from PE headers, and fills `LoadedModule` records. File I/O bridges sanitizer file abstractions to Win32 handles. Exception-related helpers classify structured exceptions by sanitizer flag settings and decode register/address information from `EXCEPTION_RECORD` and `CONTEXT`. Reporting code writes to the configured file descriptor and falls back to `OutputDebugStringA` when stderr is unavailable.

## Dependencies
Depends heavily on `windows.h`, `psapi.h`, Win32 VM/file/process APIs, sanitizer common runtime infrastructure, mutexes, placement new, file abstractions, atomic futex wrappers, module metadata classes, and optional TraceLogging support when `SANITIZER_WIN_TRACE` is enabled.

## Integration Points
This file is the main Windows backend for sanitizer common abstractions. AddressSanitizer, ThreadSanitizer, the symbolizer, reporting paths, shadow-memory setup, module lookup, and exception handling all call into these entry points instead of using POSIX implementations.

## Risks
Coverage is intentionally uneven: many APIs are `UNIMPLEMENTED()` or stubbed (`MapFileToMemory`, `GetPwd`, subprocess support, random generation, several resource-limit helpers), so higher layers must tolerate partial Windows support. Memory mapping semantics differ from POSIX, and the code relies on nuanced `VirtualAlloc`/`VirtualFree` behavior, PE-header parsing, and architecture-specific exception register decoding. The file is also broad enough that regressions can affect unrelated sanitizer subsystems at once.

## Test/Build Signals
Built only for `SANITIZER_WINDOWS`. Build signals include successful linkage against `psapi`, `synchronization.lib`, and optional TraceLogging libraries. Runtime signals come from Windows sanitizer smoke tests that exercise shadow mapping, reporting, module listing, file output, futex emulation, and structured-exception classification; stubbed functions represent known feature gaps rather than tested behavior.
