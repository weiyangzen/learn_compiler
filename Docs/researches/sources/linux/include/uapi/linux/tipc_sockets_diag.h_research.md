# Research: sources/linux/include/uapi/linux/tipc_sockets_diag.h

## Purpose
This header defines the AF_TIPC socket diagnostic request structure used with the Linux sock_diag interface to query open TIPC sockets.

## Important APIs/Data Structures
`struct tipc_sock_diag_req` is the only exported structure. It carries `sdiag_family`, which must identify AF_TIPC, `sdiag_protocol`, which must be zero, a zero padding field, and `tidiag_states`, the socket-state mask to query.

## Control Flow
Userspace constructs the request and sends it through the sock_diag netlink path. The kernel validates the family/protocol fields, filters sockets using `tidiag_states`, and returns diagnostic messages through the broader sock_diag ABI.

## Dependencies
The header includes `linux/types.h` for fixed-width UAPI types and `linux/sock_diag.h` for the common diagnostic context.

## Integration Points
It integrates TIPC with generic socket inspection tools and any user program that enumerates sockets by address family.

## Risks
The structure is small and padding-sensitive. Nonzero protocol or padding values are documented as invalid, and state masks must be interpreted consistently by userspace and kernel.

## Test/Build Signals
Compilation should verify the request type is visible with the included headers. Runtime validation is a sock_diag query that returns TIPC sockets for selected states without kernel rejection.
