# Research: sources/llvm-project/lldb/source/Plugins/Process/POSIX/CrashReason.cpp

## Purpose
`CrashReason.cpp` formats POSIX `siginfo_t` crash details into a user-facing LLDB stop description.

## Important APIs/data structures
The file implements `GetCrashReasonString(const siginfo_t &info)`. It extracts optional lower/upper address bounds when `si_lower` and `si_upper` are available, calls `UnixSignals::CreateForHost()->GetSignalDescription`, and prefixes the result with `signal `.

## Control flow
The function conditionally populates address-bound optionals, asks host Unix signal metadata to describe the signal number, code, fault address, and bounds, asserts a non-empty description, and returns the formatted string.

## Dependencies
It depends on `CrashReason.h`, `lldb/Target/UnixSignals.h`, POSIX `siginfo_t`, and optional LLDB address typing.

## Integration points
`NativeThreadNetBSD` uses this function for SIGSEGV, SIGBUS, SIGFPE, and SIGILL stop descriptions. Other POSIX process plugins can share it for fatal signal diagnostics.

## Risks
Availability of `si_lower` and `si_upper` is platform-dependent. The assertion assumes every passed signal/code is known to `UnixSignals`; unusual signals may be risky in assert-enabled builds.

## Test/build signals
Tests should cover common fatal signals, missing lower/upper fields, and platform-specific signal codes. Build signals include host `siginfo_t` compatibility.
