# Research: sources/linux/fs/nfsd/flexfilelayoutxdr.c

## Purpose
`flexfilelayoutxdr.c` encodes NFSv4.1 pNFS flex-file layout and device-address payloads into XDR streams.

## Important APIs/Data Structures
- `nfsd4_ff_encode_layoutget()` serializes `struct pnfs_ff_layout`.
- `nfsd4_ff_encode_getdeviceinfo()` serializes `struct pnfs_ff_device_addr`.
- Internal `struct ff_idmap` holds stringified numeric uid/gid values for flex-file owner and group fields.

## Control Flow
`nfsd4_ff_encode_layoutget()` computes filehandle, data-server, mirror, and overall layout lengths, reserves one contiguous XDR region, then writes stripe unit, mirror count, data-server count, deviceid, efficiency, stateid, filehandle array, uid/gid strings, flex-file flags, and stats hint.

`nfsd4_ff_encode_getdeviceinfo()` handles the RFC case where `gd_maxcount` is zero by returning an empty notification bitmap. Otherwise it computes string and version record lengths, reserves space, then writes one netaddr and one version record containing NFS version, minor version, read size, write size, and tight-coupling flag.

## Dependencies
- SunRPC XDR stream helpers: `xdr_reserve_space()`, `xdr_stream_encode_u32()`, `xdr_encode_opaque()`, and `xdr_encode_opaque_fixed()`.
- NFSv4 helpers such as `svcxdr_encode_deviceid4()` and `stateid_opaque_t`.
- Data structure definitions from `flexfilelayoutxdr.h`.

## Integration Points
- Called through `ff_layout_ops` in `flexfilelayout.c`.
- The encoded blobs are returned by NFSv4 `LAYOUTGET` and `GETDEVICEINFO`.
- Clients consume these fields to open NFSv3 data-server I/O paths.

## Risks
- Length calculations must exactly match XDR encoding, including opaque padding; undercounting or overcounting breaks client decoding.
- UID/GID are emitted as decimal strings in `init_user_ns`, not via full NFSv4 idmapping.
- Buffer exhaustion returns NFS resource or toosmall errors; callers must propagate these protocol statuses.
- `gd_maxcount` handling is protocol-sensitive and must preserve the special zero-count behavior.

## Test/Build Signals
- Build coverage needs flex-file layout support and NFSv4 XDR helpers.
- Useful tests include decoding generated layout blobs with a pNFS client, maxcount-zero `GETDEVICEINFO`, IPv4/IPv6 address strings, and small reply buffer failures.
