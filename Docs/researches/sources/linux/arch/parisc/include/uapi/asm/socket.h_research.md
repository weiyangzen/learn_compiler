# Research: sources/linux/arch/parisc/include/uapi/asm/socket.h

## Purpose
Defines the PA-RISC socket option namespace, including the old/new time-based option aliases used by user space.

## Important APIs/Data Structures
Important macros/constants include `_UAPI_ASM_SOCKET_H`, `SOL_SOCKET`, `SO_DEBUG`, `SO_REUSEADDR`, `SO_KEEPALIVE`, `SO_DONTROUTE`, `SO_BROADCAST`, `SO_LINGER`, `SO_OOBINLINE`, `SO_REUSEPORT`.

## Control Flow
Most values are fixed constants, but the final alias layer is conditional: 64-bit user space maps `SO_TIMESTAMP*` and timeout options directly to the old command numbers, while 32-bit builds choose old or new request numbers based on `time_t` width.

## Dependencies
Direct dependencies visible in the file include `linux/posix_types.h`, `asm/sockios.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
This file integrates at the kernel/userspace ABI boundary. User-space libc headers, syscall wrappers, tracing tools, and kernel code that marshals PA-RISC ABI data all rely on the exact constants or layouts declared here.

## Risks
The main risk is ABI drift. Even small numeric or layout changes would break existing user-space binaries or tooling because these definitions are consumed outside the kernel tree.

## Test/Build Signals
Build signals are successful UAPI export and compilation by kernel and user-space consumers. Runtime validation comes indirectly from the syscalls or libc paths that use the constants or structures defined here.
