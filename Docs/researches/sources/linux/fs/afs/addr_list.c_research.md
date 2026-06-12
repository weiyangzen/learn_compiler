# Research: sources/linux/fs/afs/addr_list.c

## Purpose
Manages AFS/RxRPC server address lists, including allocation, reference counting, text/DNS parsing, IPv4/IPv6 merge ordering, and rxrpc peer appdata updates.

## Important APIs/data structures
- `struct afs_addr_list` contains refcounted RxRPC peer entries and IPv4/IPv6 counts.
- `afs_alloc_addrlist()`, `afs_get_addrlist()`, and `afs_put_addrlist()` manage lifetime with RCU freeing.
- `afs_parse_text_addrs()` parses delimited numeric address lists into a dummy VL server list.
- `afs_dns_query()` performs `afsdb` DNS lookups and parses SRV/text results.
- `afs_merge_fs_addr4()` and `afs_merge_fs_addr6()` insert unique peers in sorted order.
- `afs_set_peer_appdata()` updates RxRPC peer data when server address lists change.

## Control flow
Text parsing first counts address tokens, accounting for bracketed IPv6 and optional `+port`, then allocates a one-server VL list and address list, parses each address with `in4_pton()` or `in6_pton()`, and merges it. DNS query delegates to `dns_query()`, chooses VLDB extraction or text parsing based on returned data, and logs parse failures. Merge helpers look up RxRPC peers, deduplicate by peer pointer, preserve IPv4 before IPv6, and sort within each family by peer pointer. Peer appdata walks old and new sorted lists to set or clear server pointers.

## Dependencies
Depends on DNS resolver, RxRPC kernel peer APIs, AFS VL server list helpers from other AFS files, `afs_fs.h`/`afs_vl.h` service IDs, RCU, refcount tracing, and socket state in `struct afs_net`.

## Integration points
Used by cell setup and DNS refresh in `cell.c`, server address updates, VLDB discovery, and callback/security code that recovers `afs_server` from peer appdata.

## Risks
The parser accepts compact legacy syntaxes and delimiter switching, so malformed edge cases must not overrun or leak partially allocated lists. Peer sorting by pointer is internal and only valid for simultaneous old/new list diffing. `afs_set_peer_appdata()` has a `pn == po` branch that must advance indices to avoid stalling; this should be verified against the current source behavior and tests.

## Test/build signals
Tests should parse IPv4, bracketed IPv6, mixed delimiters, custom ports, duplicates, empty/bad tokens, DNS not-found/temp-fail cases, and address-list replacement with peer appdata set/clear validation.
