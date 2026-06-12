# Research: sources/linux/security/selinux/ibpkey.c

## Purpose
`ibpkey.c` implements a small RCU-protected cache mapping Infiniband subnet prefix plus PKey number to an SELinux SID. Policy remains authoritative, but the cache avoids repeated security-server lookups on hot Infiniband access checks.

## Important APIs/Data Structures
The exported APIs are `sel_ib_pkey_sid()`, `sel_ib_pkey_flush()`, and `sel_ib_pkey_init()`. Internal structures are `struct sel_ib_pkey_bkt`, holding a bucket size and list head, and `struct sel_ib_pkey`, holding a `pkey_security_struct`, list node, and RCU head. Constants `SEL_PKEY_HASH_SIZE` and `SEL_PKEY_HASH_BKT_LIMIT` define a 256-bucket cache with a per-bucket cap of 16 entries.

## Control Flow
`sel_ib_pkey_init()` initializes each bucket when SELinux is enabled at boot. `sel_ib_pkey_sid()` first performs an RCU read-side lookup by PKey hash and subnet prefix. On miss, `sel_ib_pkey_sid_slow()` takes `sel_ib_pkey_lock`, retries lookup, calls `security_ib_pkey_sid()` for the authoritative SID, allocates a cache entry with `GFP_ATOMIC`, and inserts it. `sel_ib_pkey_insert()` evicts the tail entry if the bucket is already at its limit. `sel_ib_pkey_flush()` removes every entry with RCU freeing.

## Dependencies
The file depends on Linux RCU lists, spinlocks, and kernel allocation helpers. Local dependencies are `initcalls.h`, `ibpkey.h`, and `objsec.h`; the actual SID lookup comes from the SELinux security server through `security_ib_pkey_sid()`.

## Integration Points
`hooks.c` calls `sel_ib_pkey_sid()` from the Infiniband PKey access hook and calls `sel_ib_pkey_flush()` on AVC policy reset through the LSM notifier callback. `initcalls.h` declares `sel_ib_pkey_init()` so SELinux initcall plumbing can initialize the table.

## Risks
The cache key must include both subnet prefix and PKey number; using only the PKey hash for bucket selection is fine but makes collision handling essential. Cache insertion runs under a spinlock with `GFP_ATOMIC`, so allocation failure is intentionally non-fatal. Flush and eviction use RCU, so list mutation must stay under the lock and readers must hold `rcu_read_lock()`.

## Test/Build Signals
Build coverage requires `CONFIG_SECURITY_INFINIBAND`. Runtime signals include successful PKey access decisions, cache hit/miss behavior across repeated access checks, policy reload flushing, and no use-after-free reports under RCU debugging or lockdep.
