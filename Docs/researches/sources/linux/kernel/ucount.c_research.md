# Research: sources/linux/kernel/ucount.c

## Purpose

`ucount.c` tracks per-user counts and rlimit usage across user namespace ancestry. It also registers per-user-namespace sysctls that control namespace and watch/mark limits.

## Important APIs/Data Structures

- `init_ucounts` is the initial root user count object.
- The global nulls hlist hash table maps `(user_namespace, kuid)` to `struct ucounts`.
- `alloc_ucounts()`, `get_ucounts()` via refs, and `put_ucounts()` manage object lifetime.
- `inc_ucount()`/`dec_ucount()` enforce namespace object limits.
- `inc_rlimit_ucounts()`, `dec_rlimit_ucounts()`, `inc_rlimit_get_ucounts()`, `dec_rlimit_put_ucounts()`, and `is_rlimit_overlimit()` manage hierarchical rlimit counts.
- `setup_userns_sysctls()` and `retire_userns_sysctls()` handle per-namespace sysctl tables.

## Control Flow

Allocation first searches the RCU-protected hash table and then, under `ucounts_lock`, resolves races before publishing a new object and taking a user namespace reference. Count increments walk from the target `ucounts` up through parent namespace `ucounts`, incrementing each only if below its namespace maximum; failure unwinds prior increments.

Rlimit accounting similarly walks the namespace chain, adding or subtracting values and comparing against the effective maximum inherited from each namespace. Initialization registers the base `/proc/sys/user` directory, sets up init user namespace sysctls, publishes `init_ucounts`, and seeds the init `NPROC` rlimit count.

## Dependencies

The file depends on sysctl support, RCU/refcount helpers, hlist-null traversal, user namespace structures, credential/current user helpers, atomic long operations, hashing, slab allocation, and kmemleak.

## Integration Points

User namespace creation and UTS namespace creation use `inc_ucount()` to enforce configured counts. Process and IPC-like rlimit paths use the rlimit helpers. Per-namespace sysctl registration exposes tunables under `user`.

## Risks

Hierarchical unwind must exactly mirror partial increments to avoid leaks or underflows. Sysctl table copies must be freed on namespace teardown. Limits can change while increments run, so checks use `READ_ONCE()` but still operate on live policy. RCU and spinlock rules must be preserved for hash publication and deletion.

## Test/Build Signals

Build with `CONFIG_SYSCTL` and optional inotify/fanotify entries. Runtime checks include exhausting namespace limits, changing per-namespace sysctls, validating rlimit over-limit detection across nested namespaces, and watching for `WARN_ON_ONCE()` underflows during decrement paths.
