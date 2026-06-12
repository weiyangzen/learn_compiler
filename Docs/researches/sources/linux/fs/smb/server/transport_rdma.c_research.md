# Research: sources/linux/fs/smb/server/transport_rdma.c

## Purpose
Implements the KSMBD SMB Direct transport over RDMA by adapting the shared `linux/smbdirect` socket layer to `ksmbd_transport_ops`.

## Important APIs/Data Structures
`struct smb_direct_transport` embeds `struct ksmbd_transport` and stores a `struct smbdirect_socket`. `struct smb_direct_listener` tracks listener port, thread, and socket for InfiniBand/RoCE and iWARP. Exported APIs include `ksmbd_rdma_init`, `ksmbd_rdma_stop_listening`, `ksmbd_rdma_capable_netdev`, `init_smbd_max_io_size`, and `get_smbd_max_read_write_size`.

## Control Flow
Initialization starts listeners on port 445 for InfiniBand/RoCE and 5445 for iWARP. Each listener accepts SMB Direct sockets in a kthread, allocates a KSMBD connection/transport, and runs `ksmbd_conn_handler_loop`. Transport ops delegate read, writev, RDMA read, and RDMA write to smbdirect socket helpers.

## Dependencies
Depends on `linux/smbdirect.h`, RDMA node capability checks, KSMBD connection allocation, protocol constants, and the SMB Direct namespace imported by `MODULE_IMPORT_NS("SMBDIRECT")`.

## Integration Points
Connection handling is shared with TCP through `ksmbd_transport_ops`. SMB2 read/write paths can query RDMA max IO size and issue RDMA data transfers through transport callbacks.

## Risks
Listener cleanup must stop threads and release sockets in all partial-initialization failures. RDMA parameter negotiation values are bounded but hardware-dependent. Connection hash insertion uses a zero hash, unlike TCP's per-IP hash.

## Test/Build Signals
Requires `CONFIG_SMB_SERVER_SMBDIRECT` and smbdirect support. Runtime signals include listener creation on both ports, RDMA-capable netdev detection, SMB Direct negotiate success, normal send/receive, RDMA read/write transfers, and listener shutdown.
