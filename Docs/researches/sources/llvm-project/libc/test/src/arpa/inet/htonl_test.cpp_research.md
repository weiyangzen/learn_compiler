# Research: sources/llvm-project/libc/test/src/arpa/inet/htonl_test.cpp

## Purpose
Tests `htonl`, the 32-bit host-to-network byte-order conversion function.

## Important APIs/Data Structures
Uses `LIBC_NAMESPACE::htonl`, `LIBC_NAMESPACE::ntohl`, `uint32_t`, and compile-time byte-order macros from endian support.

## Control Flow
Smoke test compares a known value against swapped output on little-endian hosts and unchanged output on big-endian hosts. Complete test verifies `htonl(ntohl(x)) == x`.

## Dependencies
Includes endian support, `htonl.h`, `ntohl.h`, and the unit-test framework.

## Integration Points
Protects public IPv4/network byte-order conversion behavior.

## Risks
Round-trip testing alone would not catch symmetric wrong implementations, so the endian-specific constant check is the key signal.

## Test/Build Signals
Passing signal is correct endian-specific conversion and inverse round trip.
