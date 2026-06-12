# Research: sources/linux/drivers/net/vxlan/vxlan_mdb.c

## Purpose

`vxlan_mdb.c` implements VXLAN multicast database support behind the VXLAN netdevice MDB callbacks. It lets bridge MDB netlink requests create, replace, delete, bulk flush, dump, and get VXLAN multicast forwarding entries. It also provides the transmit-side lookup and replication path used by `vxlan_core.c` when a VXLAN packet targets multicast traffic and MDB forwarding is active.

## Important APIs/Data Structures

Externally visible functions are `vxlan_mdb_dump()`, `vxlan_mdb_add()`, `vxlan_mdb_del()`, `vxlan_mdb_del_bulk()`, `vxlan_mdb_get()`, `vxlan_mdb_entry_skb_get()`, `vxlan_mdb_xmit()`, `vxlan_mdb_init()`, and `vxlan_mdb_fini()`.

`struct vxlan_mdb_entry_key` keys entries by source address, destination multicast/group address, and source VNI. `struct vxlan_mdb_entry` stores that key in an rhashtable and keeps a list of remotes. `struct vxlan_mdb_remote` wraps a VXLAN remote destination pointer, blocked/filter-mode/protocol metadata, and a source-list hlist. `struct vxlan_mdb_src_entry` represents source-filter entries attached to a remote. `struct vxlan_mdb_config` is the parsed netlink request form used by add/delete paths, while `struct vxlan_mdb_flush_desc` describes bulk-delete filters.

The rhashtable layout is described by `vxlan_mdb_rht_params`. The file also defines nested netlink policies for MDB entry attributes, source lists, get attributes, and bulk-delete attributes.

## Control Flow

Add and delete requests start with `vxlan_mdb_config_init()`, which validates the bridge MDB entry, requires the VXLAN netdevice ifindex, rejects VID and non-permanent add/replace state, validates IPv4/IPv6 group protocols, and requires nested entry attributes. `vxlan_mdb_config_attrs_init()` parses group/source, filter mode, source lists, remote destination IP, destination port, remote VNI, outgoing ifindex, source VNI, and routing protocol. It rejects multicast sources, non-multicast groups except the all-zero entry, a source on the all-zero entry, source-list attributes on non-`(*, G)` entries, and empty `(*, G)` INCLUDE entries.

`__vxlan_mdb_add()` obtains or creates an entry, then adds or replaces a remote. Creating the first entry sets `VXLAN_F_MDB` in the device configuration so the transmit path will check MDB before regular FDB forwarding. Remote creation allocates a `struct vxlan_rdst`, initializes a dst cache, records remote encapsulation data, installs source-filter entries, links the remote, notifies RTM_NEWMDB, and increments `mdb_seq`. Replace paths create a new remote destination, replace source state, update flags/filter/protocol, notify, and free the old remote after the update. Source-list additions also create corresponding `(S, G)` forwarding entries, marking them blocked for EXCLUDE cases.

Delete finds the exact entry and remote destination, sends RTM_DELMDB, removes source-derived forwarding entries, frees remote state with RCU, drops an empty MDB entry from the rhashtable, clears `VXLAN_F_MDB` when the last entry is removed, and increments `mdb_seq`. Bulk delete parses optional remote/IP/port/VNI/protocol/source-VNI filters and iterates entries/remotes, removing matches and then pruning empty entries.

Dump and get paths format bridge MDB netlink messages. Dump uses `vxlan_mdb_dump_ctx` indices for resumable multipart dumps and emits each remote as `MDBA_MDB_ENTRY_INFO`. Get parses a group key, allocates a reply large enough for all remotes on that group, and unicasts the reply.

Transmit lookup in `vxlan_mdb_entry_skb_get()` only considers multicast destination Ethernet packets, derives `(S, G)` or `(*, G)` keys from IPv4/IPv6 inner packet addresses and the source VNI, and falls back to the all-zero entry for non-link-local multicast when no specific entry exists. `vxlan_mdb_xmit()` replicates the skb to each eligible remote, skipping blocked remotes and `(*, G)` INCLUDE remotes, then sends clones/original packets through `vxlan_xmit_one()`.

## Dependencies

The file depends on bridge MDB netlink structures, rhashtable, rtnetlink, skb helpers, IPv4/IPv6 address validation helpers, and the VXLAN private header. It uses shared VXLAN helpers for address conversion, address size, transmit encapsulation, and VXLAN device state. It is initialized and finalized from `vxlan_core.c` device lifecycle and is called from `vxlan_core.c` transmit logic when `VXLAN_F_MDB` is set.

## Integration Points

The main integration point is the VXLAN Ethernet netdevice ops table in `vxlan_core.c`, where `.ndo_mdb_add`, `.ndo_mdb_del`, `.ndo_mdb_del_bulk`, `.ndo_mdb_dump`, and `.ndo_mdb_get` route bridge MDB requests into this file. Runtime transmit integration is through `vxlan_mdb_entry_skb_get()` and `vxlan_mdb_xmit()`. Netlink notification integration uses `RTNLGRP_MDB` and RTM_NEWMDB/RTM_DELMDB messages. The all-zero and `(S, G)` forwarding behavior integrates with normal VXLAN remote encapsulation by reusing `struct vxlan_rdst`.

## Risks

MDB state is RCU-visible while add/delete operations run under RTNL, so remote and source-list mutation must preserve reader safety. Source-filter replacement is subtle because it temporarily marks existing sources for deletion, adds/reuses requested sources, and then removes stale derived `(S, G)` entries. The key model mixes bridge MDB semantics, VXLAN source VNI, and remote encapsulation VNI; wrong defaults can send multicast traffic to an unexpected overlay VNI. The file toggles `VXLAN_F_MDB` dynamically, so missed entry cleanup can leave the transmit path checking stale MDB state. Packet lookup uses inner IP headers and only supports IPv4/IPv6 multicast semantics; malformed or short packets must fail closed without consuming normal unknown multicast/broadcast behavior incorrectly.

## Test/Build Signals

Build signals are successful compilation with VXLAN and bridge MDB netdevice operations enabled; IPv6 paths are conditional on `CONFIG_IPV6`. Runtime tests should exercise `bridge mdb` add/replace/delete/dump/get against a VXLAN device, including `(*, G)`, `(S, G)`, all-zero entries, source-list INCLUDE/EXCLUDE modes, remote port/VNI/ifindex attributes, source VNI in collect-metadata mode, and bulk flush filters. Packet tests should verify multicast replication to multiple remotes, skip behavior for blocked remotes, fallback from `(S, G)` to `(*, G)` to all-zero entries, and no MDB interception for broadcast or link-local multicast fallback cases. Teardown should leave `VXLAN_F_MDB` clear and the MDB rhashtable empty.
