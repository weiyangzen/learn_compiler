# Research: sources/icecream/services/getifaddrs.cpp

## Purpose
`getifaddrs.cpp` provides a portability layer for network interface enumeration and a helper for building bind addresses from interface names. On systems lacking native `getifaddrs()`, it reconstructs interface records with `ioctl()` calls.

## Important APIs/Data Structures
- `kde_getifaddrs()` builds a linked list of `kde_ifaddrs` structures.
- `kde_freeifaddrs()` frees fallback-allocated interface storage.
- `build_address_for_interface(struct sockaddr_in&, const std::string&, int)` resolves an interface name to an IPv4 bind address or falls back to `INADDR_ANY`.
- Internal fallback storage combines `kde_ifaddrs`, `sockaddr`, and interface-name buffers in one allocation.

## Control Flow
- If the system has `<ifaddrs.h>`, the header aliases directly to libc.
- Otherwise `kde_getifaddrs()` opens an IPv4 datagram socket, enumerates interfaces via `SIOCGIFCONF`, then enriches each entry with flags, netmask, and broadcast or destination address.
- `build_address_for_interface()` handles empty-string and `lo` fast paths, then scans the interface list for the requested IPv4 address.

## Dependencies
- `config.h` feature macros decide whether native or fallback code is used.
- Socket and `ioctl` APIs from the OS.
- `logging.h` for errors during enumeration and address resolution.

## Integration Points
- `comm.cpp` uses interface enumeration when sending scheduler UDP broadcasts.
- Any daemon bind path can use `build_address_for_interface()` to honor a configured interface name.

## Risks
- The fallback implementation is IPv4-only and ignores IPv6 completely.
- Interface discovery uses many per-interface `ioctl()` calls; partial failures abort the whole list.
- `build_address_for_interface()` only matches exact interface names and returns an error if the interface exists without an IPv4 address.

## Test/Build Signals
- No dedicated tests exist in the listed subset.
- Build depends on platform socket headers and correct `config.h` feature detection for `HAVE_IFADDRS_H`.
