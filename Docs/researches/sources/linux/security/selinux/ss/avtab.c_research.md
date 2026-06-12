# Research: sources/linux/security/selinux/ss/avtab.c

## Purpose

This file implements the SELinux access vector table, the hash table used for type enforcement allow/audit/type-transition rules and extended permissions. It includes allocation, insertion, ordered lookup, destruction, binary policy read/write, debug statistics, and slab cache initialization.

## Important APIs/Data Structures

- Slab caches `avtab_node_cachep` and `avtab_xperms_cachep` allocate table nodes and extended permission payloads.
- `avtab_insert_nonunique()`, `avtab_search_node()`, and `avtab_search_node_next()` support normal and conditional rule lookup.
- `avtab_read_item()` parses a single binary policy rule, including old and new formats.
- `avtab_read()` and `avtab_write()` serialize full tables.
- `avtab_alloc()`, `avtab_alloc_dup()`, `avtab_init()`, and `avtab_destroy()` manage table lifetime.

## Control Flow

Rules are hashed by target class, target type, and source type, then stored in sorted chain order by `avtab_node_cmp()`. Normal insertion rejects duplicate non-extended-permission keys, while conditional insertion allows nonunique entries. Search stops early when sorted order proves no later match is possible. Policy reading validates type/class IDs, specifier count, policy version support for extended permissions, and datum type before insertion. Destruction frees xperm payloads before node slabs.

## Dependencies

The file depends on `policydb.h` validation helpers, `policy_file` read/write helpers, `hash.h` access-vector hashing, SELinux policy version constants, and kernel allocation/slab APIs.

## Integration Points

The policy database owns primary and conditional avtabs. Security service decision computation searches avtabs for access, audit, type transition, and xperm data. Conditional policy loading uses the nonunique insertion path and later toggles `AVTAB_ENABLED` bits.

## Risks

Policy parsing is strict; malformed specifiers, unsupported xperms, invalid classes/types, duplicate rules, or truncated input abort table load. `avtab_write_item()` declares its buffer based on `cur->datum.u.xperms`, which relies on callers not dereferencing the xperm member for non-xperm entries in a way that matters at runtime. Extended permission entries are nonunique, so callers must iterate with `avtab_search_node_next()`.

## Test/Build Signals

Policy load tests should cover old and current avtab formats, extended permissions, conditional xperms version gating, duplicate rejection, and invalid type/class rejection. Debug builds can call `avtab_hash_eval()` to inspect chain distribution.
