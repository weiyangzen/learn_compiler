# Research: sources/llvm-project/libc/include/llvm-libc-macros/linux/sys-socket-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/linux/sys-socket-macros.h` provides platform-specific macro definitions for socket domains, socket types, message flags, and control-message helpers.

## Important APIs and Data Structures

Important macros exported or controlled here include `AF_UNSPEC`, `AF_UNIX`, `AF_LOCAL`, `AF_INET`, `AF_INET6`, `SOCK_STREAM`, `SOCK_DGRAM`, `SOCK_RAW`, `SOCK_RDM`, `SOCK_SEQPACKET`, `SOCK_PACKET`, `SOCK_CLOEXEC`, `SOCK_NONBLOCK`, `SOL_SOCKET`, `SO_DEBUG`, `SO_REUSEADDR`, `SO_TYPE`, `SO_ERROR`, `SO_DONTROUTE`, `SO_BROADCAST`, `SO_SNDBUF`, `SO_RCVBUF`, `SO_KEEPALIVE`, `SO_OOBINLINE`, and 38 more.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are none declared. Conditional compilation keys visible in the file include none declared.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
