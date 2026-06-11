# Research: sources/llvm-project/llvm/lib/Support/Windows/Signals.inc

Source group: `group-006393-bcf7dc2a69c6`
Grouped report: `Docs/researches/groups/group-006393-bcf7dc2a69c6_research.md`

## `sources/llvm-project/llvm/lib/Support/Windows/Signals.inc`
- Purpose: Windows-specific crash/interrupt support for LLVM `sys::signals`, including stack traces, Ctrl-C handling, temp-file cleanup, and minidump generation.
- Important symbols/configuration: dynamic `DbgHelp.dll` loading via `load64BitDebugHelp`; global handler state (`InterruptFunction`, `FilesToRemove`, `OneShotPipeSignalFunction`, `CriticalSection`); `LLVMUnhandledExceptionFilter`, `LLVMConsoleCtrlHandler`, `Cleanup`, `WriteWindowsDumpFile`; `NativeMachineType` selects unwinder architecture.
- Dependencies: Win32 APIs (`SetUnhandledExceptionFilter`, `SetConsoleCtrlHandler`, registry APIs, `MiniDumpWriteDump`, `StackWalk64`), LLVM `raw_ostream`, `Process`, `FileSystem`, `Path`, `IOSandbox`, UTF conversion and Windows error mapping.
- Integration role: backs public APIs such as `RemoveFileOnSignal`, `PrintStackTraceOnErrorSignal`, `SetInterruptFunction`, `AddSignalHandler`, and `RunInterruptHandlers`; cooperates with `llvm-symbolizer` first, then falls back to DbgHelp symbolization.
- Risks: heavy use of global mutable state and manual critical-section discipline; `RegisterHandler()` enters the critical section and relies on callers to leave it; several features are partial/unimplemented (`printMarkupContext`, info-signal support, DebugLoc origin tracking); `CleanupExecuted` prevents late registrations; console handler runs on a separate OS thread, so reentrancy and ordering matter.
- Study notes: minidump location/type honors WER `LocalDumps` registry keys unless `CrashDiagnosticsDirectory` overrides it; broken-pipe exceptions are explicitly ignored in `CleanupOnSignal`; sandbox is disabled around crash/interrupt paths to avoid IO restrictions during diagnostics.
