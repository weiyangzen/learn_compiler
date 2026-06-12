# Research: sources/llvm-project/lldb/source/Core/Communication.cpp

## Purpose
`Communication.cpp` implements `lldb_private::Communication`, a small transport wrapper around `lldb_private::Connection`. It centralizes connect, disconnect, read, write, write-all, connection replacement, and status-to-string behavior used by higher-level LLDB communication classes.

## Important APIs/Data Structures
- `Communication::Connect`, `Disconnect`, `IsConnected`, and `HasConnection` manage the lifetime and state of the underlying `ConnectionSP`.
- `Communication::Read` delegates to `ReadFromConnection`; `Write` serializes writers with `m_write_mutex`.
- `Communication::WriteAll` loops until the requested byte count is written or the connection status stops being `eConnectionStatusSuccess`.
- `Communication::SetConnection` installs a new `std::unique_ptr<Connection>` after disconnecting the old one.
- `Communication::ConnectionStatusAsString` maps every known `lldb::ConnectionStatus` enum value to user-readable text.

## Control Flow
Construction leaves the object without a connection and defaults `m_close_on_eof` to true. `Connect` first calls `Clear`, logs the attempt, then delegates to the installed connection if present. `Disconnect` delegates but intentionally keeps the shared connection object alive because access is not globally synchronized. Reads and writes snapshot `m_connection_sp`; writes additionally take `m_write_mutex`. Error paths set `Status::FromErrorString("Invalid connection.")`, set `eConnectionStatusNoConnection`, and return zero bytes.

## Dependencies
The file depends on `lldb/Utility/Connection.h` for the concrete transport interface, `Status` for error reporting, `LLDBLog`/`Log` for communication tracing, and standard mutex/string utilities. It does not create socket, pipe, or file transports itself.

## Integration Points
Higher layers can subclass or compose this class to use LLDB connection plugins while preserving common status handling and write serialization. The `ConnectionStatusAsString` helper is a shared presentation function for diagnostics and logging. `SetConnection` is the handoff point from transport factory code into this wrapper.

## Risks
Only writes are mutex-protected; comments explicitly note that the connection pointer is not protected for broader multi-threaded mutation. A concurrent `SetConnection` or `Disconnect` racing with read/write would rely on shared ownership snapshots but not on a stronger state protocol. `WriteAll` assumes that a successful zero-byte write will not repeat indefinitely; this depends on `Connection::Write` implementations returning a non-success status when progress is impossible.

## Test/Build Signals
Useful signals include unit or integration coverage for invalid-connection reads/writes, partial writes through `WriteAll`, connect/disconnect status propagation, and logging-enabled communication paths. Build coverage should compile this file with the `Connection`, `Status`, and logging headers; runtime coverage needs a fake `Connection` to force success, timeout, EOF, and no-connection statuses.
