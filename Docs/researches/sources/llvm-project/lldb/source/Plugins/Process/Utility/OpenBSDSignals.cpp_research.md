# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/OpenBSDSignals.cpp

## Purpose
`OpenBSDSignals.cpp` defines OpenBSD-specific signal metadata for LLDB.

## Important APIs/data structures
It implements `OpenBSDSignals::OpenBSDSignals` and `OpenBSDSignals::Reset`. The reset table augments generic Unix signals with OpenBSD entries such as `SIGTHR`, `SIGPWR`, and `SIGINFO`.

## Control flow
Construction resets the inherited table. `Reset` calls `UnixSignals::Reset`, then adds OpenBSD-specific numeric mappings and behavior flags.

## Dependencies
It depends on `OpenBSDSignals.h`, optional `<csignal>`, and `UnixSignals`.

## Integration points
OpenBSD process plugins use this class for signal display and debugger stop policy.

## Risks
Signal numbering is OS-specific. Using this table for a non-OpenBSD target, or letting it drift from OpenBSD, would cause wrong names and policies.

## Test/build signals
OpenBSD build and runtime signal tests should cover the added signals and default suppress/stop/notify flags.
