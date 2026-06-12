# Research: sources/linux/fs/afs/addr_prefs.c

## Purpose
Implements configurable address preferences for AFS server address selection. It parses proc writes, maintains an RCU-published preference table, and stamps priorities onto address lists.

## Important APIs/data structures
- `struct afs_addr_preference` and `struct afs_addr_preference_list` are manipulated through sorted insert/delete helpers.
- `afs_proc_addr_prefs_write()` processes `add` and `del` commands from `/proc/fs/afs/addr_prefs`.
- `afs_parse_address()` parses IPv4/IPv6 addresses with optional subnet masks.
- `afs_cmp_address_pref()` compares address/subnet ordering and match strength.
- `afs_get_address_preferences_rcu()` and `afs_get_address_preferences()` apply priority values to `afs_addr_list` entries.

## Control flow
Writes lock the proc file inode, clone or allocate a candidate preference list, split each newline-delimited command into words, dispatch to add/delete, increment the list version, publish the new list with RCU, release-store the version, and free the old list after an RCU grace period. Add parses protocol/address/priority, searches the family-specific sorted range, updates exact matches, or inserts new/subnet-specific entries. Application checks version first, then under RCU compares each peer remote address against matching-family preferences and writes priority values.

## Dependencies
Depends on proc/seq network namespace plumbing, RxRPC remote address access, RCU, memory barriers, Linux address parsers, and AFS net/address-list structures in `internal.h`.

## Integration points
Address preferences influence server rotation/selection elsewhere by updating `alist->addrs[i].prio`. The proc entry is built outside this file but calls `afs_proc_addr_prefs_write()`.

## Risks
Command parsing mutates the input buffer and stops at newlines; multi-command and whitespace handling need coverage. Sorted subnet matching must preserve IPv4/IPv6 partitioning via `ipv6_off`. Version memory ordering is explicit and must be preserved if the data structure changes. Existing priority values are only updated on version change.

## Test/build signals
Tests should write add/delete commands for IPv4/IPv6 exact and subnet entries, invalid masks/protocols/priorities, repeated updates, multiple commands in one write, and verify priority application after RCU publication.
