# Research: sources/linux/arch/mips/include/asm/socket.h

## Purpose
This header defines the MIPS-specific in-kernel socket-type enumeration used to preserve binary compatibility with the architecture’s userspace ABI.

## Important APIs/Data Structures
The core data structure is `enum sock_type`, with explicit numeric values for `SOCK_DGRAM`, `SOCK_STREAM`, `SOCK_RAW`, `SOCK_RDM`, `SOCK_SEQPACKET`, `SOCK_DCCP`, and `SOCK_PACKET`. The header also defines `ARCH_HAS_SOCKET_TYPES` to tell generic networking headers that MIPS provides its own enum.

## Control Flow
There is no runtime control flow. The important effect is compile-time override: by defining `ARCH_HAS_SOCKET_TYPES`, the architecture prevents the generic definition in `include/linux/net.h` from taking precedence.

## Dependencies
The file includes `<uapi/asm/socket.h>` and relies on the wider socket ABI already defining the socket-related constants and option numbers expected by userspace.

## Integration Points
Generic networking code that wants `enum sock_type` on MIPS integrates through this header rather than the generic enum definition. The explicit numeric assignments keep kernel and userspace in sync for socket creation and type reporting.

## Risks
The main risk is ABI compatibility: changing enum values would break binaries. The comment explicitly says MIPS must override the generic enum for binary-compat reasons, so the values are not just local implementation details.

## Test/Build Signals
Build signal: successful networking-header compilation with `ARCH_HAS_SOCKET_TYPES` respected. Runtime confidence comes from socket creation and type handling matching the long-standing MIPS ABI values.
