# Research: sources/icecream/services/getifaddrs.h

## Purpose
`getifaddrs.h` is the portability-facing interface for network-interface enumeration. It either aliases libc `getifaddrs()` or declares Icecream’s fallback `kde_*` variant, then exposes a helper for building a bindable IPv4 address from an interface name.

## Important APIs/Data Structures
- `kde_ifaddrs` mirrors the standard `ifaddrs` layout when native support is unavailable.
- `kde_getifaddrs()` and `kde_freeifaddrs()` are the abstraction boundary for callers.
- `build_address_for_interface()` is the high-level helper most callers actually need.

## Control Flow
- Compile-time feature detection selects either macro aliases to libc or custom declarations for the fallback implementation.
- At runtime the public contract is uniform either way.

## Dependencies
- `config.h` feature checks.
- Socket and interface headers such as `<sys/socket.h>` and `<net/if.h>`.
- Standard C++ `std::string` for the bind helper.

## Integration Points
- `comm.cpp` includes this header to enumerate broadcast-capable interfaces.
- Server bind/setup code can consume `build_address_for_interface()` without caring whether the platform has native `getifaddrs()`.

## Risks
- The fallback structure must remain layout-compatible enough for Icecream’s own consumers.
- The API is IPv4-oriented because `build_address_for_interface()` works with `sockaddr_in`.

## Test/Build Signals
- Successful compilation across platforms is the main signal; correctness depends on the feature macro branch matching the target OS.
- No listed test file directly covers this header.
