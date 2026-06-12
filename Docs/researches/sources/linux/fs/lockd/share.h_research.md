# Research: sources/linux/fs/lockd/share.h

## Purpose
`share.h` declares DOS-style share reservation state used by lockd server-side share and unshare handling.

## Important APIs/Data Structures
`LOCKD_SHARE_SVID` is a sentinel share owner id. `struct nlm_share` stores a linked-list node, caller name, owner handle (`xdr_netobj`), file handle, mode/access bits, and pointer to the next share.

## Control Flow
This header has no runtime control flow. It defines the data shape manipulated by server-side share management code outside this subset.

## Dependencies
It depends on `xdr.h` for `struct xdr_netobj` and NLM file-handle types.

## Integration Points
`struct nlm_file` in `lockd.h` contains `struct nlm_share *f_shares`; server share code uses this header to attach share reservations to files. XDR service code decodes NLM share arguments into compatible structures.

## Risks
Share state ownership and list linkage are external to this header. Caller and owner netobj lifetimes must be managed by the share implementation. The sentinel SVID must not collide with normal server IDs.

## Test/Build Signals
Signals come from server-side NLM SHARE/UNSHARE procedures, share conflict tests, and compile coverage of lockd server share code.
