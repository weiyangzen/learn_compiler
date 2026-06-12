# Research: sources/linux/tools/include/uapi/asm-generic/socket.h

## Purpose

`asm-generic/socket.h` defines generic Linux socket option numbers and related socket constants for UAPI consumers.

## Important APIs and Data Structures

Important macros include `SOL_SOCKET`, classic options such as `SO_REUSEADDR`, `SO_SNDBUF`, `SO_RCVBUF`, timestamp options, BPF attach/detach options, busy-poll options, zerocopy and txtime options, and size limits such as `SOCK_MAX`.

## Control Flow

There is no runtime behavior. The header provides numeric constants used with `setsockopt()`, `getsockopt()`, and ancillary data.

## Dependencies

It includes `<linux/posix_types.h>` and `<asm/sockios.h>`.

## Integration Points

Tools and user-space UAPI code include this header through architecture socket headers when generic socket option numbering applies.

## Risks

Socket option numbers are ABI-visible and architecture-sensitive. Timestamp old/new aliases must remain consistent with time64 transitions.

## Test and Build Signals

Signals include compile tests for socket option constants, runtime getsockopt/setsockopt smoke tests, and architecture include-path checks.
