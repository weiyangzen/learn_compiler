# Research: sources/linux/net/netlabel/netlabel_domainhash.c

## Purpose
`netlabel_domainhash.c` owns the NetLabel domain mapping table. It maps LSM domains and optional address selectors to unlabeled, CIPSOv4, or CALIPSO labeling definitions and provides lookup, add, remove, audit, and walk operations.

## Important APIs/Data Structures
- `struct netlbl_domhsh_tbl` holds the bucket array and size.
- Global RCU pointers track the hash table plus IPv4 and IPv6 default mappings.
- `netlbl_domhsh_init()` allocates and publishes the table.
- `netlbl_domhsh_add()`, `remove()`, `remove_entry()`, `remove_af4()`, and `remove_af6()` mutate mappings.
- `netlbl_domhsh_getentry()`, `getentry_af4()`, and `getentry_af6()` perform RCU-protected lookups.
- `netlbl_domhsh_walk()` supports generic netlink dumps and DOI cleanup walks.

## Control Flow
Adds validate the mapping type, address family, and DOI pointer consistency before taking the hash spinlock. New exact-domain entries are inserted into a hash bucket; default entries are stored in dedicated IPv4/IPv6 RCU pointers. If both old and new mappings are address-selector mappings for the same domain, new selectors are merged if no exact selector already exists. Removals mark entries invalid, unlink them under the spinlock, release DOI references, audit the deletion, and defer memory release with RCU. Lookups first search exact domain entries and then fall back to defaults.

## Dependencies
This file depends on RCU lists, spinlocks, NetLabel address-list helpers, audit helpers, CIPSOv4 DOI reference management, and CALIPSO DOI reference management when IPv6 is enabled.

## Integration Points
`netlabel_mgmt.c` uses it for user-space domain mapping management. `netlabel_kapi.c` uses it in the LSM-facing socket, connection, request, and packet labeling paths. CIPSOv4 and CALIPSO netlink handlers use `netlbl_domhsh_walk()` to remove mappings tied to a DOI before deleting that DOI.

## Risks
Correctness depends on RCU read locking by lookup callers and on DOI reference lifetime discipline. `AF_UNSPEC` default unlabeled mappings are split into separate IPv4 and IPv6 entries, so error paths and removal paths must handle both. Address-selector removal uses `synchronize_rcu()` for individual selector entries, which can be expensive but is expected to be rare.

## Test/Build Signals
Good signals include successful boot-time initialization with `NETLBL_DOMHSH_BITSIZE`, adding exact and default mappings, merging address selectors, removing one selector without deleting non-empty domains, and deleting DOI-backed mappings without leaked references.
