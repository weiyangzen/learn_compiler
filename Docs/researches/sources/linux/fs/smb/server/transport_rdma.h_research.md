# Research: sources/linux/fs/smb/server/transport_rdma.h

## Purpose
Declares SMB Direct transport entry points and IO-size limits, with no-op stubs when RDMA support is disabled.

## Important APIs/Data Structures
Defines `SMBD_DEFAULT_IOSIZE`, `SMBD_MIN_IOSIZE`, and `SMBD_MAX_IOSIZE`. When `CONFIG_SMB_SERVER_SMBDIRECT` is enabled, declares RDMA init/stop, netdev capability, max IO initialization, and current max read/write size query functions. Otherwise each API compiles to a harmless stub.

## Control Flow
The header lets common server startup/shutdown code call RDMA functions unconditionally. Compile-time configuration selects real transport behavior or no-op behavior.

## Dependencies
Includes `linux/smbdirect.h` after declarations and references `struct net_device` and `struct ksmbd_transport` types supplied by including contexts.

## Integration Points
Used by IPC startup configuration, server transport initialization, and SMB2 read/write sizing logic. The `init_smbd_max_io_size` call can be driven by daemon startup configuration.

## Risks
Callers must handle `get_smbd_max_read_write_size` returning zero for non-RDMA transports or disabled RDMA builds. Configuration guards must stay aligned with Kconfig symbols so the server does not expose SMB Direct when unavailable.

## Test/Build Signals
Build with RDMA disabled should link through stubs. RDMA-enabled builds should validate listener startup, network-device capability checks, and negotiated IO-size clamping between minimum and maximum values.
