# Research: sources/gcc/libgm2/libm2iso/wrapsock.c

## Purpose
This file provides a C socket wrapper for ISO Modula-2 client-side networking. It defines an opaque `clientInfo` record and exposes helpers for opening TCP connections by hostname or IP address, inspecting connection metadata, and using a small pushback buffer for character-oriented I/O.

## Important APIs/data structures
- Opaque state struct: `clientInfo` with `hostname`, `hostent *hp`, `sockaddr_in sa`, `sockFd`, `portNo`, `hasChar`, and `pbChar[MAXPBBUF]`.
- Exported APIs: `clientOpen`, `clientOpenIP`, `getClientPortNo`, `getClientHostname`, `getClientSocketFd`, `getClientIP`, `getPushBackChar`, `setPushBackChar`, `getSizeOfClientInfo`.
- Return/status type: `openResults` from `ChanConsts.h`.
- Runtime hooks: `m2iso_M2_wrapsock_init/fini/dep/ctor`.

## Control flow
When IPv4 networking headers are available, `clientOpen` ignores `SIGPIPE`, resolves the hostname with `gethostbyname`, initializes the socket address, opens a stream socket, and delegates to `clientConnect`. `clientOpenIP` follows the same pattern but fills the address from a raw integer IP. `clientConnect` performs `connect` and maps failure to `noSuchFile` and success to `opened`.

The remaining functions are accessors over the `clientInfo` fields. The pushback helpers implement a simple LIFO character buffer in `pbChar`, allowing callers to unread characters up to `MAXPBBUF`. The constructor registers the module with the runtime even though most functions are conditionally compiled behind `HAVE_NETINET_IN_H`.

## Dependencies
- `config.h` for feature gating.
- Socket/network headers such as `sys/socket.h`, `netinet/in.h`, `netdb.h`.
- `signal.h`, `unistd.h`, `string.h`, `stdlib.h`, `malloc.h`.
- `ChanConsts.h` for open status values.

## Integration points
- Built into `libm2iso` as the native implementation behind the Modula-2 `wrapsock` interface.
- Shares error vocabulary with `ErrnoCategory.cc` through `openResults`.
- Uses the same constructor-based module registration as other runtime wrappers.

## Risks
- The file comment explicitly notes it should be rewritten in C++, suggesting technical debt.
- `gethostbyname` is legacy, IPv4-only, and not thread-safe on many platforms.
- `clientOpen` accepts a `length` parameter but never uses it.
- `clientInfo.hostname` is never populated in the shown code, so `getClientHostname` may return uninitialized data.
- Connection failures collapse to `noSuchFile`, which is semantically lossy.

## Test/build signals
- Build success requires networking headers and feature macros to be coherent.
- Runtime tests should verify hostname and IP connection paths, accessor correctness, and pushback buffer boundaries.
- The presence of `getSizeOfClientInfo` suggests the Modula-2 side allocates opaque storage of the exact native size; mismatches there are critical integration tests.
