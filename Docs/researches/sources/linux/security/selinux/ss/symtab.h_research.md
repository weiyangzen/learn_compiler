# Research: sources/linux/security/selinux/ss/symtab.h

## Purpose

`symtab.h` declares the SELinux string-to-datum symbol table abstraction used by policy loading and runtime name lookups.

## Important APIs/Data Structures

- `struct symtab` contains a `struct hashtab table` keyed by strings and `nprim`, the number of primary names in that policy namespace.
- `symtab_init()` creates the underlying hash table.
- `symtab_insert()` inserts a name/datum pair.
- `symtab_search()` retrieves a datum by name.

## Control Flow

The header establishes a thin contract: callers initialize a symbol table with an expected size, insert allocated names and datums while parsing policy, assign `nprim` from the policy header, and later search by text name or iterate the underlying hashtab for indexing and serialization.

## Dependencies

It depends on `hashtab.h` for storage and iteration semantics and on SELinux integer types available through included headers.

## Integration Points

`policydb.h` embeds eight symbol tables in `struct policydb`; `policydb.c` fills, indexes, writes, and destroys them. `services.c` searches them for context parsing, class/permission lookup, boolean preservation, and audit rule construction.

## Risks

`nprim` is separate from the underlying element count and is trusted by index arrays, so malformed or inconsistent policy data can cause validation failures. Key and datum ownership is external to the symtab API and must be handled by policy-specific cleanup callbacks.

## Test/Build Signals

Successful builds require `hashtab` availability. Runtime signals include correct policy name lookups, proper handling of aliases versus primary names, and clean teardown of all symbol namespaces.
