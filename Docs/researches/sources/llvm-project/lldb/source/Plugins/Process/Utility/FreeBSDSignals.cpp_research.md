# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/FreeBSDSignals.cpp

## Purpose
`FreeBSDSignals.cpp` defines FreeBSD-specific signal metadata for LLDB. It augments the generic Unix signal table with FreeBSD signal codes and real-time signal numbering.

## Important APIs/data structures
The file implements `FreeBSDSignals::FreeBSDSignals` and `FreeBSDSignals::Reset`. `Reset` calls `UnixSignals::Reset`, then uses `AddSignalCode` and `AddSignal` to install code descriptions and FreeBSD-only signals.

## Control flow
Construction invokes `Reset`. On FreeBSD builds, `ADD_SIGCODE` uses `static_assert` to verify compiled system constants match LLDB's expected numeric values before registering signal codes. Non-FreeBSD builds register the numeric table without those compile-time checks.

## Dependencies
It depends on `FreeBSDSignals.h`, `UnixSignals`, optional `<csignal>`, and signal-code constants such as `ILL_*`, `FPE_*`, `BUS_*`, and `SEGV_*`.

## Integration points
FreeBSD process plugins use this class to decide whether LLDB should stop, suppress, or notify for a signal and how to print signal-specific fault codes.

## Risks
Signal-code numeric drift between FreeBSD versions can cause incorrect descriptions or compile-time assertion failures. Some entries include address-print options, so wrong codes can affect diagnostic output.

## Test/build signals
FreeBSD build bots validate `static_assert` assumptions. Runtime tests should cover signal display for SIGILL, SIGFPE, SIGBUS, SIGSEGV, and FreeBSD real-time signals.
