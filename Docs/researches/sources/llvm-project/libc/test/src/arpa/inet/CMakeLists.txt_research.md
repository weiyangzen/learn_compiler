# Research: sources/llvm-project/libc/test/src/arpa/inet/CMakeLists.txt

## Purpose
Registers ARPA inet unit tests for byte-order conversion and IPv4 address parsing functions.

## Important APIs/Data Structures
Uses `add_custom_target(libc_arpa_inet_unittests)` and `add_libc_unittest` for `htonl`, `htons`, `inet_addr`, `inet_aton`, `ntohl`, and `ntohs`.

## Control Flow
Each CMake block declares a test source and its implementation dependencies. Paired byte-order tests depend on both host-to-network and network-to-host functions to verify round trips.

## Dependencies
Depends on inet source targets for `htonl`, `htons`, `inet_addr`, `inet_aton`, `ntohl`, and `ntohs`.

## Integration Points
Connects public `arpa/inet` libc functions to the unit-test suite.

## Risks
Interdependent round-trip tests can miss identical inverse bugs if both directions are wrong in the same way, though smoke tests also check endian-specific constants.

## Test/Build Signals
CMake should produce six inet unit-test targets under `libc_arpa_inet_unittests`.
