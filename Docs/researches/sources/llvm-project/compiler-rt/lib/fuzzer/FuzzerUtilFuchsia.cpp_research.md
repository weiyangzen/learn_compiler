# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerUtilFuchsia.cpp

## Purpose
Implements libFuzzer utility behavior for Fuchsia/Zircon, replacing POSIX signal and process assumptions with Zircon events, exception channels, and fdio spawning.

## Important APIs and Data Structures
Key APIs are `StartRssThread`, `SetSignalHandler`, `SleepSeconds`, `GetPid`, `GetPeakRSSMb`, `ExecuteCommand`, output capture, `SearchMemory`, `DiscardOutput`, `PageSize`, and `SetThreadName`. Internal state includes `SignalHandler`, `SignalHandlerEvent`, crash trampoline assembly, and scoped cleanup helpers.

## Control Flow
Fuchsia starts dedicated threads for alarm, crash, and RSS monitoring. Crash handling creates a Zircon exception channel, reads crashing thread registers, rewrites the thread to enter a trampoline that calls libFuzzer's crash callback, and marks the exception handled. Command execution builds fdio spawn actions and waits for process termination.

## Dependencies
Compiled only for `LIBFUZZER_FUCHSIA`. Depends on Zircon syscalls, fdio spawn APIs, sanitizer logging hooks, and listed `FuzzerInternal.h`/`FuzzerUtil.h`.

## Integration Points
Platform-specific implementation behind `FuzzerUtil.h`. Signal callbacks call into `Fuzzer` static handlers; command execution supports merge/fork flows; RSS thread enforces memory limits.

## Risks
Crash handling is architecture-specific for x86_64, aarch64, and riscv. Exception handling modifies crashed-thread register state and relies on sanitizer unwinding expectations. Fuchsia lacks `/dev/null`, requiring custom FD discard behavior.

## Test and Build Signals
Fuchsia builds, crash artifact tests, RSS limit tests, alarm timeout tests, and subprocess merge tests are required to validate this path.
