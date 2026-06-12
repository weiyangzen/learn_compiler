# Research: sources/llvm-project/lldb/include/lldb/Core/Communication.h

## Purpose
Declares a synchronous communication wrapper around a pluggable `Connection`. It provides a stable read/write/connect/disconnect interface while allowing the underlying connection object to change.

## Important APIs/Data Structures
`Communication` stores `ConnectionSP m_connection_sp`, a write mutex, and `m_close_on_eof`. APIs include `Clear`, `Connect`, `Disconnect`, `IsConnected`, `HasConnection`, `GetConnection`, `Read`, `Write`, `WriteAll`, `SetConnection`, `ConnectionStatusAsString`, close-on-EOF accessors, and protected `ReadFromConnection`.

## Control Flow
Clients install a `Connection`, connect to a URL, perform synchronous reads and serialized writes, and disconnect/clear on shutdown. `WriteAll` loops until all data is written or a terminal status occurs.

## Dependencies
Depends on LLDB connection/status enums, `Timeout`, `Connection`, `Status`, mutexes, and strings.

## Integration Points
Used by debugger transports and protocol layers; `ThreadedCommunication` builds on the same conceptual interface for asynchronous read-thread behavior.

## Risks
Reads and writes are synchronous unless a higher layer adds threading. Connection status and error propagation must be handled by callers. The write mutex serializes writes but does not make the entire connection protocol transactional.

## Test/Build Signals
Connection tests, remote/debug-server communication tests, EOF/close behavior tests, and write-all partial-write tests validate this layer.
