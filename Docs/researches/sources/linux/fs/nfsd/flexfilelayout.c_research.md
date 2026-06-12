# Research: sources/linux/fs/nfsd/flexfilelayout.c

## Purpose
`flexfilelayout.c` implements a minimal pNFS flex-file layout provider where the metadata server also acts as the data server and both paths address the same storage.

## Important APIs/Data Structures
- `ff_layout_ops` is the exported `struct nfsd4_layout_ops` instance for flex-file layouts.
- `nfsd4_ff_proc_layoutget()` constructs a `struct pnfs_ff_layout` for a whole-file layout segment.
- `nfsd4_ff_proc_getdeviceinfo()` constructs a `struct pnfs_ff_device_addr` containing NFSv3 version, payload sizes, and server network address.
- `nfsd4_ff_proc_layoutcommit()` currently accepts layout commits with `nfs_ok`.

## Control Flow
On `LAYOUTGET`, the code allocates one `pnfs_ff_layout`, sets flags to avoid layout commit, avoid I/O through the metadata server, and disallow read I/O on RW segments, assigns uid/gid, generates a deviceid from the filehandle, copies the filehandle, and expands the requested segment to the whole file.

On `GETDEVICEINFO`, the code allocates a device address, reports NFSv3.0 as the data-server protocol, uses the RPC service max payload for read/write sizes, formats the request destination address as `tcp` or `tcp6` plus port bytes, and marks the device as not tightly coupled.

## Dependencies
- `flexfilelayoutxdr.h` for flex-file structures and encoder declarations.
- `pnfs.h` for `nfsd4_layout_ops`, deviceid helpers, and layout operation contracts.
- `vfs.h`, SunRPC address helpers, and kernel networking address structures.

## Integration Points
- NFSv4.1 pNFS dispatch calls `ff_layout_ops` for flex-file `LAYOUTGET`, `GETDEVICEINFO`, and `LAYOUTCOMMIT`.
- Encoding is delegated to `flexfilelayoutxdr.c`.
- Device IDs are tied to NFSD filehandles and export pNFS state.

## Risks
- This is deliberately simple: one mirror, one data server, one filehandle, whole-file layouts, and MDS-as-DS behavior.
- The UID adjustment for read-only layouts creates synthetic non-owner credentials to avoid write permission on read segments; permission semantics are subtle.
- Address formatting depends on `rq_daddr`; incorrect destination selection would hand clients unusable data-server addresses.
- Allocation failures must set segment length to zero for failed `LAYOUTGET`.

## Test/Build Signals
- Requires NFSD NFSv4/pNFS flex-file build coverage.
- Runtime tests should exercise `LAYOUTGET`, `GETDEVICEINFO` over IPv4 and IPv6, client I/O through the returned data-server address, and layout commit handling.
