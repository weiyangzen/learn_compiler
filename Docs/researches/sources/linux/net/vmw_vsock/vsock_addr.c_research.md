# Research: sources/linux/net/vmw_vsock/vsock_addr.c

## Purpose
Implements small exported helpers for initializing, validating, comparing, binding, unbinding, and casting AF_VSOCK socket addresses.

## Important APIs/Data Structures
The main data structure is `struct sockaddr_vm`, using `svm_family`, `svm_cid`, `svm_port`, and `svm_flags`. Exported helpers are `vsock_addr_init()`, `vsock_addr_validate()`, `vsock_addr_bound()`, `vsock_addr_unbind()`, `vsock_addr_equals_addr()`, and `vsock_addr_cast()`.

## Control Flow
`vsock_addr_init()` zeroes the structure and assigns AF_VSOCK, CID, and port. `vsock_addr_validate()` rejects null addresses, non-AF_VSOCK families, and flags outside `VMADDR_FLAG_TO_HOST`. `vsock_addr_bound()` checks whether the port is not `VMADDR_PORT_ANY`; `vsock_addr_unbind()` resets CID and port to wildcard values. `vsock_addr_cast()` verifies the input length is large enough, casts the unsized sockaddr pointer, and then calls the validator.

## Dependencies
Depends on kernel socket definitions, `net/sock.h`, and public vsock address constants from `net/vsock_addr.h`. Exported symbols are GPL-only, so in-kernel vsock users consume them directly.

## Integration Points
Used by AF_VSOCK core and transports when interpreting bind/connect sockaddr arguments and maintaining local/remote address state. The cast helper is the boundary from generic socket address buffers to typed vsock addresses.

## Risks
Validation currently permits only `VMADDR_FLAG_TO_HOST`; adding new flags requires updating `svm_valid_flags`. `vsock_addr_cast()` checks minimum size but does not copy the address, so callers must ensure the underlying buffer lifetime and alignment are valid. Equality ignores flags and family, intentionally comparing only CID and port.

## Test/Build Signals
Compiled into vsock address support. Tests should cover null address validation, invalid family, invalid flags, short sockaddr lengths, wildcard unbind behavior, and equality comparisons with matching and differing CID/port values.
