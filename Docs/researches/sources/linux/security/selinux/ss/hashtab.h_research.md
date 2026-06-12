# Research: sources/linux/security/selinux/ss/hashtab.h

## Purpose

This header defines SELinux's generic hash table abstraction and inline insert/search routines parameterized by caller-provided hash and comparison functions.

## Important APIs/Data Structures

- `struct hashtab_key_params` holds a hash callback and sorted comparison callback.
- `struct hashtab_node` stores opaque key/datum pointers and a next pointer.
- `struct hashtab` stores bucket array, slot count, and element count.
- `struct hashtab_info` stores debug chain statistics.
- Inline `hashtab_insert()` and `hashtab_search()` implement sorted chained insertion/search.
- Non-inline APIs provide init, raw insert, map, duplicate, destroy, and stats.

## Control Flow

Insertion calls `cond_resched()`, rejects zero-sized/full tables, hashes the key, scans the sorted chain, rejects exact duplicates, and delegates allocation to `__hashtab_insert()`. Search hashes and scans until it finds equality or passes the sorted position.

## Dependencies

The header depends on kernel integer types, errno, and scheduler `cond_resched()`. Callers must provide stable comparison ordering compatible with search early-exit behavior.

## Integration Points

Policy symbol tables and boolean maps use this as their storage substrate. It is intentionally generic, so ownership and key semantics live in the caller's policydb/symtab code.

## Risks

Comparison callbacks must impose the same order used by insertion; otherwise search can stop early and miss entries. `HASHTAB_MAX_NODES` prevents `nel` overflow but does not resize tables. Raw node destruction does not own payloads.

## Test/Build Signals

Tests should cover callback ordering, duplicate rejection, search miss after sorted early stop, table-full behavior, and map callback error propagation.
