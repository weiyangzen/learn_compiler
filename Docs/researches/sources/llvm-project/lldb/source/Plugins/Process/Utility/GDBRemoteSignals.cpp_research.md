# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/GDBRemoteSignals.cpp

## Purpose
`GDBRemoteSignals.cpp` provides the initial signal table used for the GDB Remote Serial Protocol. It gives remote sessions a protocol-defined baseline before platform-specific signal information is supplied.

## Important APIs/data structures
It implements default and copy constructors plus `GDBRemoteSignals::Reset`. `Reset` clears `m_signals` and registers signal numbers, names, suppress/stop/notify defaults, descriptions, and aliases.

## Control flow
Default construction calls `Reset`. Copy construction clones an existing `UnixSignals` table. Reset is data-table driven through many `AddSignal` calls.

## Dependencies
The file depends on `GDBRemoteSignals.h` and inherited `UnixSignals` storage and APIs.

## Integration points
GDB remote process plugins use this table before `PlatformRemoteGDBServer` can replace or enrich it with actual platform signals.

## Risks
The GDB remote table is generic and not a perfect match for every OS. Treating it as final can produce wrong signal names or stop policies on unusual targets.

## Test/build signals
Remote debugging tests that report stops via `T` packets exercise this table. Build coverage comes through ProcessUtility.
