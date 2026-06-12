# Research: sources/linux/include/uapi/linux/auto_fs.h

## Purpose
`auto_fs.h` defines the autofs protocol versions, packet formats, notification types, and per-mount ioctl constants used between the kernel autofs filesystem and userspace automount daemons.

## Important APIs/Data Structures
Constants define protocol version 5, min/max protocol versions, subversion 6, wait-queue token type, packet types, ioctl magic, ready/fail/catatonic/protover/timeout/expire ioctls, expire flags, and autofs mount types. Packet records include `autofs_packet_hdr`, missing and expire packets, `autofs_packet_expire_multi`, `union autofs_packet_union`, `struct autofs_v5_packet`, and `union autofs_v5_packet_union`. `enum autofs_notify` defines expire notification modes.

## Control Flow
The kernel sends missing/expire packets to the daemon when path lookup or expiry needs userspace handling. The daemon performs mounts or unmounts, then replies with ready or fail using the wait token. Ioctls query protocol versions, set timeout, ask whether umount is possible, and trigger expiration.

## Dependencies
The header includes `linux/types.h`, `linux/limits.h`, and userspace `sys/ioctl.h`.

## Integration Points
It integrates autofs filesystem instances, automount daemons, and the newer `/dev/autofs` control ABI from `auto_dev-ioctl.h`.

## Risks
Protocol packet layouts and token width differ by architecture conditions, so compatibility matters. If daemons mishandle wait tokens or packet names, kernel lookups can hang or fail incorrectly.

## Test/Build Signals
Signals include autofs daemon build coverage, protocol version negotiation, missing/expire packet parsing tests, ready/fail behavior, timeout/expire ioctl tests, and 32-bit/64-bit token layout checks.
