# Research: sources/linux/include/uapi/linux/sunrpc/debug.h

## Purpose
`debug.h` defines the SUNRPC debug mask and proc/sysctl selector constants. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `none declared in this header`; ioctl or command macros `none declared in this header`; and notable constants/attributes `RPCDBG_XPRT, RPCDBG_CALL, RPCDBG_DEBUG, RPCDBG_NFS, RPCDBG_AUTH, RPCDBG_BIND, RPCDBG_SCHED, RPCDBG_TRANS, RPCDBG_SVCXPRT, RPCDBG_SVCDSP, RPCDBG_MISC, RPCDBG_CACHE, RPCDBG_ALL`.
The header exposes 14 preprocessor definitions, 0 named struct/union/enum references, and 8 enum entries or anonymous-enum constants detected from the file.

## Control flow
user space and debug controls combine RPCDBG_* bit masks, while the enum provides stable indexes for rpc_debug, nfs_debug, nfsd_debug, nlm_debug, and related flags. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: none in this header; it relies on surrounding UAPI include context and literal constants.

## Integration points
consumed by SUNRPC/NFS tooling and kernel debug controls; it has no external include dependencies. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
debug masks are operational controls rather than protocol data; stale tools may expect old proc entries even if runtime support changes. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/sunrpc/debug.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
