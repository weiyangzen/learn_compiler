# Research: sources/linux/net/netlabel/netlabel_calipso.c

## Purpose
`netlabel_calipso.c` provides the NetLabel control-plane integration for CALIPSO over IPv6. It registers the CALIPSO generic netlink family, implements ADD/REMOVE/LIST/LISTALL handlers for CALIPSO DOI definitions, and exports wrapper functions that dispatch to a registered `struct netlbl_calipso_ops` packet engine.

## Important APIs/Data Structures
- `netlbl_calipso_ops_register()` installs the CALIPSO operation table with `xchg()` and returns the previous table.
- `calipso_doi_add/remove/getdef/putdef/walk()` wrap DOI lifecycle operations.
- `calipso_sock_*`, `calipso_req_*`, `calipso_skbuff_*`, `calipso_getattr()`, `calipso_optptr()`, and cache helpers wrap the packet/socket CALIPSO implementation.
- `struct netlbl_calipso_doiwalk_arg` carries dump state for DOI LISTALL.
- `struct netlbl_domhsh_walk_arg` carries DOI and audit state while deleting domain mappings that reference a removed DOI.
- `calipso_genl_policy` validates `NLBL_CALIPSO_A_DOI` and `NLBL_CALIPSO_A_MTYPE`.

## Control Flow
`netlbl_calipso_genl_init()` registers a generic netlink family named by `NETLBL_NLTYPE_CALIPSO_NAME`. ADD requires DOI and mapping type; only `CALIPSO_MAP_PASS` is constructed in this file. REMOVE walks the NetLabel domain hash and removes every CALIPSO mapping with the target DOI before removing the DOI from the CALIPSO engine. LIST fetches one DOI and replies with its mapping type. LISTALL walks all CALIPSO DOI definitions and emits multipart replies.

## Dependencies
This file depends on generic netlink, NetLabel audit helpers, `netlabel_domainhash`, `netlabel_mgmt` protocol accounting, and the external CALIPSO engine exposed through `<net/calipso.h>` and `struct netlbl_calipso_ops`. Most wrapper APIs return `-ENOMSG` when no operations table is registered; ADD returns `-EOPNOTSUPP` if CALIPSO support is unavailable.

## Integration Points
The file is called from `netlbl_netlink_init()` to register user-space commands. `netlabel_kapi.c` calls the wrapper functions to label IPv6 sockets, request sockets, and sk_buffs. `netlabel_domainhash.c` stores `struct calipso_doi *` references and releases them on mapping removal. Successful ADD/REMOVE updates `netlabel_mgmt_protocount`.

## Risks
The ops pointer is replaced atomically but readers only use `READ_ONCE()`, so implementers must ensure operation-table lifetime is stable. REMOVE has a cross-subsystem ordering dependency: domain mappings must be removed before the DOI is dropped. Generic netlink validation is intentionally non-strict for compatibility, so handlers perform important presence/type checks themselves.

## Test/Build Signals
Build coverage depends on IPv6: the header stubs out `netlbl_calipso_genl_init()` when `CONFIG_IPV6` is disabled. Useful runtime signals are successful generic netlink registration, ADD/LIST/REMOVE operations for `CALIPSO_MAP_PASS`, protocol count changes, and absence of stale domain mappings after DOI removal.
