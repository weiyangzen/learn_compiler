# Research: sources/llvm-project/lldb/source/Plugins/Process/POSIX/CrashReason.h

## Purpose
`CrashReason.h` declares a small POSIX helper for converting `siginfo_t` crash information into a string.

## Important APIs/data structures
The only API is `std::string GetCrashReasonString(const siginfo_t &info)`.

## Control flow
Callers pass the stop signal information captured from ptrace or another native process API, and the implementation returns a formatted signal/crash reason.

## Dependencies
The header depends on LLDB types, `<csignal>` for `siginfo_t`, and `<string>`.

## Integration points
Native POSIX process plugins include this header when they need fatal-signal stop descriptions for threads.

## Risks
The function is declared in the global namespace, not `lldb_private`, so name collision risk is higher than for most LLDB helpers.

## Test/build signals
Build signals include `siginfo_t` availability on the target platform. Functional signals include callers preserving and forwarding real `siginfo_t` contents.
