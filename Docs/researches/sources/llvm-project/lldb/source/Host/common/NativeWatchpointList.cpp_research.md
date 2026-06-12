# Research: sources/llvm-project/lldb/source/Host/common/NativeWatchpointList.cpp

## Purpose
`NativeWatchpointList.cpp` implements a simple process-level watchpoint registry for native debugging backends. It records watchpoint metadata by address after lower-level setup succeeds.

## Important APIs and Data Structures
`NativeWatchpointList` owns `m_watchpoints`, a map from address to watchpoint descriptors containing address, size, flags, and hardware/software status. Public methods are `Add`, `Remove`, and `GetWatchpointMap`.

## Control Flow
`Add` inserts or replaces the entry for an address and returns success. `Remove` erases the address and returns success even if no entry existed. `GetWatchpointMap` exposes a const reference to the registry.

## Dependencies
The file depends on `NativeWatchpointList.h`, LLDB `Status`, address types, and `Log` indirectly through the include.

## Integration Points
`NativeProcessProtocol` calls this list after applying watchpoints across threads and reads it through `GetWatchpointMap` for process state queries.

## Risks
The list does not detect duplicates or removal of nonexistent watchpoints. It does not synchronize access internally, so callers must use process-level locking if concurrent mutation is possible. It stores metadata only; it does not reflect whether individual thread hardware registers remain correctly programmed after thread changes.

## Test/Build Signals
Tests should cover add, replace-at-same-address, remove existing and missing entries, and map contents after process-level watchpoint operations.
