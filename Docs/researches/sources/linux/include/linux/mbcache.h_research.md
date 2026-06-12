# Research: sources/linux/include/linux/mbcache.h

## Purpose
Declares the metadata block cache used by filesystems to share and look up reusable keyed values. It provides reference-counted hash entries with deletion, lookup, iteration, and touch operations.

## Important APIs/Data Structures
- `struct mb_cache_entry` holds list/hash linkage, atomic refcount, stable key, flags, and stable user value.
- Flags `MBE_REFERENCED_B` and `MBE_REUSABLE_B` track reclaim and reuse behavior.
- `mb_cache_create()`/`mb_cache_destroy()` manage cache lifetime.
- Entry APIs include create, get, find-first/next, delete-or-get, wait-unused, touch, put, and low-level free.

## Control Flow
Filesystems create a cache, insert entries by key/value, acquire references for lookups, and release with `mb_cache_entry_put()`. When the refcount reaches zero, the inline put path calls `__mb_cache_entry_free()`. Delete-or-get lets callers either remove an unused entry or obtain a reference if still busy.

## Dependencies
Includes hash, bitlock hlist, list, atomic, and fs definitions. The implementation depends on per-chain bit locking and wait queues via `wake_up_var()`.

## Integration Points
Used by filesystem metadata sharing paths, especially where a hash key maps to a reusable on-disk or in-memory metadata value. It integrates with kernel reclaim/refcounting patterns rather than exposing a generic cache object.

## Risks
Refcount semantics are central: entries are guaranteed hashed only while refcount is positive. Forgetting `put()` leaks entries; using an entry after final put is unsafe. Delete races require using the provided delete-or-get/wait-unused helpers.

## Test/Build Signals
Build coverage comes from filesystem users. Runtime signals include stable lookup under concurrent insert/delete, no refcount underflow, correct wakeups when refcount drops near unused, and cache destruction without leaked entries.
