# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_win.cpp

## Purpose
`sanitizer_win.cpp` implements the Windows platform layer for sanitizer_common: virtual memory, file IO, environment capture, module listing, stack/TLS discovery, timing, signal/exception context handling, process utilities, and reporting hooks.

## Important APIs/Data Structures
Important APIs include `GetPageSize()`, `MmapOrDie()`, `MmapAlignedOrDieOnFatalError()`, `MmapFixedOrDie()`, `ReservedAddressRange` methods, `GetThreadStackTopAndBottom()`, `ListOfModules::init()`, `Atexit()`, file read/write helpers, `IsHandledDeadlyException()`, `SignalContext` methods, `ReadBinaryName()`, `GetRandom()`, and `GetNumberOfCPUs()`.

## Control Flow
The file maps sanitizer abstractions onto Windows APIs such as `VirtualAlloc`, `VirtualFree`, `VirtualProtect`, `GetModuleFileName`, `EnumProcessModules`, `GetCurrentThreadStackLimits`, `Sleep`, `QueryPerformanceCounter`, file handles, and exception context records. It captures selected environment variables early, queues sanitizer atexit callbacks until process termination, and translates Windows exceptions into sanitizer signal context fields.

## Dependencies
It is gated by `SANITIZER_WINDOWS` and depends on Windows, PSAPI, IO, sanitizer common/file/libc/mutex/placement-new headers, `sanitizer_win_defs.h`, and optional TraceLogging support.

## Integration Points
This file is the Windows implementation behind shared sanitizer_common APIs used by ASan, TSan, UBSan, and related runtimes. It also integrates with report writing, module symbolization, deadly signal installation, and allocator memory mapping.

## Risks
Windows memory APIs differ from POSIX around reservation, commitment, partial unmapping, and overcommit, which makes fixed mappings and allocator tests sensitive. Exception classification is controlled by runtime flags. Module enumeration and preferred-base detection must handle DLL, EXE, and unload races. Some APIs are stubs or no-ops on Windows, such as core dumping and process wait helpers.

## Test/Build Signals
Build signals are Windows sanitizer_common targets compiling across x86, x64, ARM, and ARM64. Runtime signals include successful shadow mapping, file IO, module dumps, exception reports with register dumps, stack/TLS bounds in unit tests, and sanitizer tests that exercise `ReservedAddressRange` and memory protection behavior.
