# Research: sources/llvm-project/lldb/include/lldb/Host/common/NativeWatchpointList.h

## Purpose
Defines shared watchpoint bookkeeping for native process and thread implementations.

## Important APIs and Data Structures
`NativeWatchpoint` stores address, size, watch flags, and hardware/software classification. `NativeWatchpointList` owns a `WatchpointMap` and exposes `Add`, `Remove`, and `GetWatchpointMap`.

## Control Flow
A platform plugin validates and installs a watchpoint, then records it in the list; removal deletes by address. The map is read back for protocol reporting and synchronization with thread register state.

## Dependencies
Depends on LLDB address types, `Status`, and `std::map`.

## Integration Points
Integrated into `NativeProcessProtocol`, `NativeThreadProtocol`, and hardware debug support reporting.

## Risks
The list is address-keyed, so overlapping watchpoints and architecture alignment constraints must be handled before insertion. Failure paths must keep the map synchronized with hardware registers.

## Test/Build Signals
Signals include watchpoint API tests under native debugging configurations and compile coverage for hardware-debug-capable platforms.
