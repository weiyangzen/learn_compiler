# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/clip_tbl.h

## Purpose

This header declares the cxgb4 CLIP table data structures and public functions used to manage offload local IP address entries.

## Important APIs/data structures

- `struct clip_entry` holds an entry lock, `refcount_t`, list linkage, and a union of IPv4 `sockaddr_in` or IPv6 `sockaddr_in6`.
- `struct clip_tbl` records the CLIP table resource range, hash table size, global rwlock, free-entry count, free list, backing allocation pointer, and flexible-array hash bucket lists.
- `CLIPT_MIN_HASH_BUCKETS` requires at least two buckets so IPv4 and IPv6 can split the table.
- Public functions include `t4_init_clip_tbl()`, `t4_cleanup_clip_tbl()`, `cxgb4_clip_get()`, `cxgb4_clip_release()`, `clip_tbl_show()`, and `cxgb4_update_root_dev_clip()`.

## Control flow

The header itself has no executable control flow. It defines the contract consumed by `clip_tbl.c`: callers initialize `struct clip_tbl`, acquire/release address references through exported functions, optionally populate IPv6 entries from root devices, and eventually clean the table.

## Dependencies

The structures require Linux refcount, spinlock, rwlock, list, socket address, atomic, seq_file, netdevice, and flexible-array support. Function prototypes refer to `struct adapter` and `struct net_device`, with `struct adapter` supplied by `cxgb4.h` users.

## Integration points

`struct adapter` contains a `struct clip_tbl *clipt`, so this header is part of the adapter-level offload address-management interface. It is included by `clip_tbl.c` and any module that needs CLIP get/release or debug display operations.

## Risks

- Locking discipline is split between the table rwlock and per-entry spinlock; users must go through the provided APIs rather than manipulating entries directly.
- The union relies on the address family fields to interpret stored address bytes correctly.
- The flexible array uses `__counted_by(clipt_size)`, so allocation must set `clipt_size` consistently with the number of list heads.

## Test/build signals

The header is validated by successful compilation of `clip_tbl.c` and any cxgb4 offload users. Structure layout problems would typically show as compiler errors, list corruption, wrong debug output, or CLIP lookup/refcount failures at runtime.
