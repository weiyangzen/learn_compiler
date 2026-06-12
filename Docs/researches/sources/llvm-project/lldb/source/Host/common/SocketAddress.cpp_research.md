# Research: sources/llvm-project/lldb/source/Host/common/SocketAddress.cpp

## Purpose
Implements `lldb_private::SocketAddress`, a compact wrapper around IPv4/IPv6 `sockaddr` storage used by LLDB host socket classes. The file normalizes address-family handling, string conversion, port access, localhost/any-address setup, address lookup, and equality checks while staying self-contained for Darwin `debugserver` use.

## Important APIs/Data Structures
- `SocketAddress` constructors and assignment operators accept `sockaddr`, `sockaddr_in`, `sockaddr_in6`, `sockaddr_storage`, and `addrinfo`.
- `GetLength`, `GetMaxLength`, `GetFamily`, and `SetFamily` hide platform differences such as BSD/Darwin `sa_len`.
- `GetIPAddress`, `GetPort`, and `SetPort` translate between network and host byte order.
- `GetAddressInfo` and `getaddrinfo` wrap system resolver output into a `std::vector<SocketAddress>`.
- Windows has a local `inet_ntop` fallback for older SDKs.

## Control Flow
Construction either clears storage or copies a specific socket structure. `getaddrinfo` delegates to `GetAddressInfo`, then stores the first resolved address. `SetToLocalhost` and `SetToAnyAddress` switch on address family, initialize family and port, then set loopback/any bytes. Equality compares family, length, and IP address bytes; it intentionally does not compare port.

## Dependencies
Depends on socket system headers, `lldb/Host/SocketAddress.h`, and `lldb/Host/PosixApi.h`. It avoids broader LLVM dependencies by design.

## Integration Points
Used by TCP/UDP socket code for binding, connecting, accepting, and URI formatting. Its `operator sockaddr*` support from the header lets callers pass instances directly to `bind`, `connect`, `getsockname`, and `getpeername`.

## Risks
Unsupported families assert in `GetFamilyLength` and otherwise produce empty/zero results. Equality ignoring port is appropriate for connection-origin filtering in the current TCP listener but can surprise callers expecting full endpoint comparison. The Windows IPv6 fallback does not compress zero runs.

## Test/Build Signals
Build coverage must include POSIX and Windows socket configurations. Behavior is indirectly tested through TCP/UDP socket tests, address resolution, localhost binding, and accept-filter paths.
