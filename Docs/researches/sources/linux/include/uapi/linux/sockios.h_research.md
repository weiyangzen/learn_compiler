# Research: sources/linux/include/uapi/linux/sockios.h

## Purpose
`sockios.h` defines the socket ioctl command numbers for legacy networking configuration and socket queue/timestamp queries. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `timeval, timespec`; ioctl or command macros `SIOCINQ, SIOCOUTQ, SOCK_IOC_TYPE, SIOCGSTAMP_NEW, SIOCGSTAMPNS_NEW, SIOCGSTAMP, SIOCGSTAMPNS, SIOCADDRT, SIOCDELRT, SIOCRTMSG, and 71 more`; and notable constants/attributes `SIOCINQ, SIOCOUTQ, SOCK_IOC_TYPE, SIOCGSTAMP_NEW, SIOCGSTAMPNS_NEW, SIOCGSTAMP, SIOCGSTAMPNS, SIOCADDRT, SIOCDELRT, SIOCRTMSG, SIOCGIFNAME, SIOCSIFLINK, SIOCGIFCONF, SIOCGIFFLAGS, and 68 more`.
The header exposes 83 preprocessor definitions, 2 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
user space passes these constants to ioctl() on sockets or network devices; the kernel dispatches by numeric SIOC range to socket, routing, netdevice, ARP/RARP, bonding, bridge, VLAN, ethtool, MII, namespace, and timestamp handlers. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <asm/bitsperlong.h>, <asm/sockios.h>. These are the only dependencies visible in the listed source file.

## Integration points
included by networking UAPI consumers and protocols needing stable SIOC values; it layers generic Linux values over asm/sockios.h and asm/bitsperlong.h for architecture-specific base ioctls. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
ABI numbers are fixed and shared with many legacy tools; timestamp aliases depend on word size and time_t layout, so compat builds must select the OLD or NEW command intentionally. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/sockios.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
