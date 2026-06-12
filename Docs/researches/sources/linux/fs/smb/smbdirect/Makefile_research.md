# Research: sources/linux/fs/smb/smbdirect/Makefile

## Purpose
Lists the object composition for the common SMB Direct support module.

## Important APIs/Data Structures
The Makefile builds `smbdirect.o` when `CONFIG_SMBDIRECT` is enabled. The composite object includes `socket.o`, `connection.o`, `mr.o`, `rw.o`, `debug.o`, `connect.o`, `listen.o`, `accept.o`, `devices.o`, and `main.o`.

## Control Flow
Kernel kbuild concatenates the listed `smbdirect-y` objects into the `smbdirect.o` target. There is no runtime control flow in this file.

## Dependencies
Depends on the `CONFIG_SMBDIRECT` symbol from the adjacent Kconfig and on source files in the same `smbdirect` directory.

## Integration Points
The resulting object provides the shared socket, connection, memory registration, read/write, debug, connect/listen/accept, device, and module entry support consumed by KSMBD's RDMA transport through `linux/smbdirect.h`.

## Risks
Missing an object from `smbdirect-y` can cause unresolved symbols only in RDMA-enabled builds. Adding objects without matching Kconfig dependencies can break non-RDMA build variants.

## Test/Build Signals
Build with `CONFIG_SMBDIRECT=m` and built-in-compatible RDMA configs. Link output should include one composite `smbdirect.o`, and KSMBD RDMA transport should resolve smbdirect socket/listener/read-write symbols.
