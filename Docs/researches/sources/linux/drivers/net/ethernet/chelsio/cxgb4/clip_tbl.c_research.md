# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/clip_tbl.c

## Purpose

This file implements the cxgb4 CLIP table, which tracks local IPv4/IPv6 addresses used by offloaded connections and programs IPv6 CLIP entries into firmware. It provides lookup/reference management, address population from netdevices, debug display, allocation, and cleanup.

## Important APIs/data structures

- `cxgb4_clip_get()` finds or allocates a `struct clip_entry` for a local address, increments its reference count, and issues a firmware allocate command for IPv6 entries.
- `cxgb4_clip_release()` decrements the reference count and returns the entry to the free list, issuing a firmware free command for IPv6 when the last user releases it.
- `cxgb4_update_root_dev_clip()` walks the physical device, master upper device, and VLAN devices to populate IPv6 CLIP entries.
- `clip_tbl_show()` emits table contents and free count through seq_file/debugfs.
- `t4_init_clip_tbl()` allocates the hash table and backing entry array; `t4_cleanup_clip_tbl()` frees them.

## Control flow

Address lookup hashes IPv4 addresses into the first half of the hash buckets and IPv6 addresses into the second half. `cxgb4_clip_get()` first scans under `read_lock_bh()`. On a hit, it drops the read lock and increments `refcnt`. On a miss, it takes `write_lock_bh()`, removes an entry from `ce_free_head`, initializes it, links it into the hashed list, stores the address, and for IPv6 calls `clip6_get_mbox()`. If no free entries remain it reports overflow and returns `-ENOMEM`.

Release mirrors lookup, then under the table write lock and entry spinlock calls `refcount_dec_and_test()`. The last release unlinks from the hash list, returns the entry to `ce_free_head`, increments `nfree`, and releases IPv6 state through `clip6_release_mbox()`.

Root-device updates use `__in6_dev_get()` and `addr_list` under the IPv6 device lock, then scan upper master and VLAN devices under the caller's RCU context assumptions.

## Dependencies

This file depends on `cxgb4.h` for `struct adapter`, `netdev2adap()`, mailbox helpers, and firmware command definitions, and on `clip_tbl.h` for table structures. It uses Linux jhash, list, rwlock, spinlock, refcount, atomic, IPv6 address, VLAN, bonding/upper-device, seq_file, and netdevice APIs.

## Integration points

The CLIP table is stored in `adapter->clipt` and initialized from adapter CLIP table resource ranges. Offload connection setup can call `cxgb4_clip_get()` before using a local address and `cxgb4_clip_release()` on teardown. Debugfs or proc-style output can call `clip_tbl_show()`.

## Risks

- `cxgb4_clip_get()` increments `refcnt` after dropping the read lock on a found entry. Correctness relies on the entry not being freed/reused between unlock and increment.
- IPv6 firmware allocation failure occurs after the entry has been linked into the hash list; the function returns an error without visibly unlinking the just-added entry in this code path.
- The function logs IPv4 overflow using `%pI6c`, which is IPv6 formatting and may be misleading when `v6` is false.
- `cxgb4_update_root_dev_clip()` assumes appropriate RCU protection for upper/VLAN traversal by its caller.

## Test/build signals

Build signals come from `clip_tbl.o` in the cxgb4 Makefile. Runtime validation includes CLIP table initialization with valid ranges, IPv6 address add/release firmware commands, refcount transitions under concurrent offload users, table overflow behavior, VLAN/bond IPv6 propagation, and readable `clip_tbl_show()` output.
