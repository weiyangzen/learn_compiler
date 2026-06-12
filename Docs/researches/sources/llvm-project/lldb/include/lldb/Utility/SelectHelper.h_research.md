# Research: sources/llvm-project/lldb/include/lldb/Utility/SelectHelper.h

## Purpose
`SelectHelper` wraps platform `select`-style readiness waiting for LLDB socket descriptors. It tracks read, write, and error interest sets plus timeout state in a reusable helper object.

## Important APIs/Data Structures
The class exposes `SetTimeout`, `FDSetRead`, `FDSetWrite`, `FDSetError`, `FDIsSetRead`, `FDIsSetWrite`, `FDIsSetError`, and the select execution API in the implementation. `FDInfo` stores interest flags and result flags for read/write/error sets and has `PrepareForSelect` to clear result state. The helper stores an `llvm::DenseMap<lldb::socket_t, FDInfo>` and an optional steady-clock end time.

## Control Flow
Clients add descriptors to one or more interest sets, optionally set a timeout, and invoke the helper's select operation. Before each select, descriptor result flags are cleared and OS fd sets/timeouts are prepared. After select returns, `FDIsSet*` methods report readiness captured in `FDInfo`.

## Dependencies
The header depends on `Status`, LLDB socket typedefs, LLVM `DenseMap`, and standard chrono/optional.

## Integration Points
It supports LLDB transport and communication code that needs to wait on sockets with timeout-aware status reporting. `Status` carries OS errors from failed select calls.

## Risks
Timeout accounting must handle repeated calls without extending a deadline unexpectedly. Descriptor maps can contain invalid or closed sockets if callers do not remove them. Select has platform-specific fd limits and behavior, especially around Windows sockets versus POSIX file descriptors.

## Test/Build Signals
Tests should cover read/write/error readiness, timeout expiration, invalid descriptors, repeated select calls with one deadline, and platform-specific socket behavior. Build failures affect socket communication utilities.
