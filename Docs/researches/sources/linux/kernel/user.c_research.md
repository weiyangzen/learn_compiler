# Research: sources/linux/kernel/user.c

## Purpose

`user.c` defines the initial user namespace and implements the legacy `user_struct` cache used to track per-UID resources such as process counts and optional epoll watch counters.

## Important APIs/Data Structures

- `init_user_ns` is the initial user namespace with identity UID/GID/project ID maps.
- `root_user` is the initial `struct user_struct` for root.
- `find_user()`, `alloc_uid()`, and `free_uid()` manage `user_struct` references.
- `uid_cachep`, `uidhash_table`, and `uidhash_lock` implement the UID hash cache.
- Optional `init_binfmt_misc` is exported when binfmt misc is enabled.

## Control Flow

`uid_cache_init()` creates the slab cache, initializes hash buckets, initializes root epoll accounting if needed, and inserts `root_user`. `alloc_uid()` first searches under the hash lock; on miss it allocates and initializes a new `user_struct`, initializes optional epoll counters and rate limiting, then rechecks under the lock to resolve races before insertion. `find_user()` returns a referenced existing object. `free_uid()` decrements the reference and, when it reaches zero, removes the object from the hash and frees epoll/slab resources.

## Dependencies

The file depends on slab allocation, refcounts, spinlocks safe for softirq contexts, user namespace structures, binfmt misc, epoll optional counters, rate limiting, and proc namespace support.

## Integration Points

Credential-changing paths can allocate and free per-UID `user_struct` instances. `init_user_ns` is exported for namespace-aware ID mapping and is also referenced by other namespace initialization code.

## Risks

The hash lock must be used with IRQ-safe variants because frees can occur from contexts with interrupts disabled or softirq/tasklet interactions. Races during allocation are handled by a second lookup; missing that pattern would duplicate `user_struct` objects for one UID. Optional epoll counter initialization failure aborts new UID allocation.

## Test/Build Signals

Build with optional `CONFIG_BINFMT_MISC` and `CONFIG_EPOLL`. Runtime signals include UID allocation races, refcounted free, root user initialization during `subsys_initcall`, and per-UID epoll counter creation/destruction.
