# Research: sources/llvm-project/lldb/include/lldb/Host/SocketAddress.h

## Purpose
Declares a value wrapper around IPv4, IPv6, and generic socket address storage.

## Important APIs/Data Structures
`SocketAddress` constructors/assignments from `addrinfo`, `sockaddr`, `sockaddr_in`, `sockaddr_in6`, and `sockaddr_storage`; equality; clear; length/family/IP/port accessors; localhost/any-address setters; validity predicates; and typed sockaddr accessors.

## Control Flow
A socket API fills or constructs a `SocketAddress`, then callers query or mutate family and port, compare addresses, or pass the typed storage to native socket calls.

## Dependencies
Uses platform socket address headers for Windows or POSIX, strings, vectors, and cstdint.

## Integration Points
Used by `Socket` and network connection code to avoid hand-written casts at call sites.

## Risks
Union-based storage requires correct family/length handling. IPv4/IPv6 formatting, localhost checks, and byte-order conversion for ports must be consistent.

## Test/Build Signals
Tests should construct IPv4/IPv6 addresses, set localhost/any, compare equality, inspect IP/port, and validate length/family conversions.
