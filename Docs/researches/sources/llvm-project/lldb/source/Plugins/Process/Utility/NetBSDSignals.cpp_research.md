# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NetBSDSignals.cpp

## Purpose
`NetBSDSignals.cpp` defines NetBSD-specific Unix signal metadata for LLDB.

## Important APIs/data structures
It implements `NetBSDSignals::NetBSDSignals` and `NetBSDSignals::Reset`. The reset table adds NetBSD signals such as `SIGPWR`, `SIGRTMIN`, and `SIGRTMAX` after the generic Unix reset.

## Control flow
Construction calls `Reset`, and `Reset` starts from `UnixSignals::Reset` before overriding or adding NetBSD-specific entries.

## Dependencies
It depends on `NetBSDSignals.h`, optional `<csignal>`, and inherited `UnixSignals::AddSignal`.

## Integration points
NetBSD process plugins use this class to decide signal stop/suppress/notify behavior and display platform-correct signal names.

## Risks
The table is numeric and platform-specific. Incorrect numbers or defaults can cause remote/native NetBSD sessions to stop unexpectedly or hide important signals.

## Test/build signals
NetBSD builds and process tests should validate real-time signal numbering and stop policy for NetBSD-only signals.
