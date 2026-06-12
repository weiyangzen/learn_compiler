# Research: sources/linux/security/selinux/ss/ebitmap.c

## Purpose

This file implements SELinux extensible bitmaps, used for sets such as roles, types, categories, and classes. It supports sparse linked-node storage, set operations, binary policy read/write, hashing, and optional NetLabel category conversion.

## Important APIs/Data Structures

- Slab cache `ebitmap_node_cachep` allocates `struct ebitmap_node`.
- Core operations include `ebitmap_equal()`, `ebitmap_cpy()`, `ebitmap_and()`, `ebitmap_contains()`, `ebitmap_get_bit()`, `ebitmap_set_bit()`, and `ebitmap_destroy()`.
- Serialization APIs are `ebitmap_read()` and `ebitmap_write()`.
- `ebitmap_hash()` mixes bitmap contents into a hash.
- NetLabel APIs `ebitmap_netlbl_export()` and `ebitmap_netlbl_import()` convert to/from `netlbl_lsm_catmap` when enabled.

## Control Flow

Set/copy operations traverse sparse nodes. `ebitmap_set_bit()` finds the node containing a bit, allocates a new aligned node when setting a missing bit, or removes an empty node when clearing the last bit. Policy read validates map unit size, highbit/count consistency, start alignment/order, and nonempty maps before populating nodes. Policy write emits compact 64-bit map chunks only for positive bits. NetLabel export/import walks long-sized category chunks.

## Dependencies

The file depends on kernel bit scanning, slab allocation, `jhash`, NetLabel catmaps, `policydb.h` policy-file helpers, and `ebitmap.h` inline layout macros.

## Integration Points

Ebitmaps back MLS categories, symbol sets, constraints, type sets, and policy capability-like sparse sets. MLS NetLabel conversion calls the NetLabel import/export helpers.

## Risks

`highbit` is rounded to node boundaries during read, so callers should use bitmap APIs rather than assuming it is the exact last set bit. `ebitmap_netlbl_import()` destroys the destination on failure. The read path rejects empty maps and malformed ordering; policy writers must preserve sorted, aligned maps.

## Test/Build Signals

Policy load tests should cover empty and sparse maps, malformed mapunit/start/highbit/count cases, copy failure cleanup, set/clear node removal, contains bounds checking, and NetLabel category import/export when `CONFIG_NETLABEL` is enabled.
