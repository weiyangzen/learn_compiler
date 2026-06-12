# Research: sources/linux/fs/nfsd/flexfilelayoutxdr.h

## Purpose
`flexfilelayoutxdr.h` defines the flex-file layout data structures shared by the flex-file layout provider and its XDR encoders.

## Important APIs/Data Structures
- `FF_FLAGS_NO_LAYOUTCOMMIT`, `FF_FLAGS_NO_IO_THRU_MDS`, and `FF_FLAGS_NO_READ_IO` are flex-file layout flags sent to clients.
- `struct pnfs_ff_netaddr` stores netid and universal address strings plus lengths.
- `struct pnfs_ff_device_addr` stores network address, NFS protocol version, read/write sizes, and tight-coupling state.
- `struct pnfs_ff_layout` stores layout flags, stats hint, uid/gid, deviceid, stateid, and filehandle.
- Encoder declarations are `nfsd4_ff_encode_getdeviceinfo()` and `nfsd4_ff_encode_layoutget()`.

## Control Flow
The header has no runtime control flow. It defines the in-memory data that `flexfilelayout.c` fills and `flexfilelayoutxdr.c` serializes.

## Dependencies
- `<linux/inet.h>` for `INET6_ADDRSTRLEN`.
- `xdr4.h` for NFSv4 layout, stateid, deviceid, and filehandle-related types.

## Integration Points
- Included by both flex-file provider and XDR implementation.
- Used by NFSv4 pNFS layout operation hooks in NFSD.

## Risks
- `FF_NETID_LEN` and `FF_ADDR_LEN` must be large enough for formatted netids and universal addresses.
- Structure fields directly map to XDR payloads; changing them requires encoder and protocol review.
- The flags describe client I/O policy, so accidental changes alter data-server behavior.

## Test/Build Signals
- Compile coverage catches mismatches between provider and encoder.
- Runtime coverage comes from NFSv4.1 flex-file `LAYOUTGET` and `GETDEVICEINFO` client interop.
