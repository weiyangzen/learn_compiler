# Research: sources/linux/include/uapi/linux/tcp.h

## Purpose
`tcp.h` defines the TCP protocol header, socket options, repair state, and diagnostic structures. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `tcphdr, tcp_word_hdr, tcp_repair_opt, tcp_repair_window, tcp_fastopen_client_fail, tcp_ca_state, tcp_info, tcp_md5sig, __kernel_sockaddr_storage, tcp_diag_md5sig, and 6 more`; ioctl or command macros `none declared in this header`; and notable constants/attributes `TCP_MSS_DEFAULT, TCP_MSS_DESIRED, TCP_NODELAY, TCP_MAXSEG, TCP_CORK, TCP_KEEPIDLE, TCP_KEEPINTVL, TCP_KEEPCNT, TCP_SYNCNT, TCP_LINGER2, TCP_DEFER_ACCEPT, TCP_WINDOW_CLAMP, TCP_INFO, TCP_QUICKACK, and 52 more`.
The header exposes 85 preprocessor definitions, 16 named struct/union/enum references, and 49 enum entries or anonymous-enum constants detected from the file.

## Control flow
network stacks parse tcphdr bits and user space configures TCP behavior through TCP_* socket options; diagnostics and repair paths exchange tcp_info, tcp_repair_opt/window, MD5/AO key structs, zero-copy receive data, and fast-open/failure enums. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>, <asm/byteorder.h>, <linux/socket.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/types.h, asm/byteorder.h, and linux/socket.h; used by libc, iproute2/ss, checkpoint/restore, and kernel TCP code. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
bitfield layout depends on byte order; socket option numbers and struct padding are fixed ABI, and security-sensitive key structures must preserve address-family and prefix semantics. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tcp.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
