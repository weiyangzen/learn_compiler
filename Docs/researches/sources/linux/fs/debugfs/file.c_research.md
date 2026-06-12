# Research: sources/linux/fs/debugfs/file.c

## Purpose
Implements debugfs file access helpers: default/noop file operations, removal-safe proxy file operations, active-user tracking, cancellation hooks, typed scalar file creators, string/blob/array helpers, register dump helpers, and device-managed seqfile creation.

## Important APIs/Data Structures
Exports `debugfs_get_aux`, `debugfs_file_get`, `debugfs_file_put`, `debugfs_enter_cancellation`, `debugfs_leave_cancellation`, `debugfs_attr_read`, `debugfs_attr_write`, typed creators such as `debugfs_create_u8/u16/u32/u64/ulong/x*/size_t/atomic_t/bool/str/blob/u32_array/regset32`, `debugfs_print_regs32`, and `debugfs_create_devm_seqfile`.

Important structures come from `internal.h`: `debugfs_fsdata` stores real or short fops, active-user refcount, completion, cancellation list, and method bitmap. Proxy operation tables include `debugfs_open_proxy_file_operations`, `debugfs_full_proxy_file_operations`, and `debugfs_full_short_proxy_file_operations`.

## Control Flow
Opening a proxied file calls `__debugfs_file_get`, lazily allocates `debugfs_fsdata`, snapshots real or short fops method availability, rejects already-unlinked dentries, and increments `active_users`. Full proxies wrap `llseek`, `read`, `write`, `poll`, and `unlocked_ioctl` by taking an active reference, invoking the real operation, and releasing the reference. Release always calls the real release and drops the fops module reference.

Removal-sensitive long operations can register a `debugfs_cancellation` with `debugfs_enter_cancellation`; removal code in `inode.c` later calls the stored cancel callback and waits for `debugfs_file_put`. Typed scalar creators choose read/write/read-only/write-only fops based on mode and use `DEFINE_DEBUGFS_ATTRIBUTE` or explicit file operations. String writes replace the pointed-to string using RCU assignment and `synchronize_rcu`; blobs and arrays read/write caller-provided buffers; register helpers print 32-bit MMIO values through seq_file.

## Dependencies
Depends on VFS `struct file_operations`, simple_attr helpers, seq_file, debugfs public headers, security lockdown checks, module fops references, PM runtime for register dumps, user-copy helpers, atomics, and the creation functions implemented in `debugfs/inode.c`.

## Integration Points
`debugfs/inode.c` assigns these proxy fops when creating debugfs files and calls removal code that relies on `debugfs_fsdata`. Drivers and subsystems use the typed `debugfs_create_*` helpers to expose diagnostic state. Lockdown policy is integrated through `security_locked_down(LOCKDOWN_DEBUGFS)`.

## Risks
Lifetime safety depends on every protected file operation pairing `debugfs_file_get` and `debugfs_file_put`. Unsafe fops users must add their own protection for callbacks after removal. Cancellation entries are stack-owned by callers, so list removal and removal-side cancellation locking must stay correct. Typed helpers expose raw caller pointers with little synchronization; callers remain responsible for backing storage lifetime and data races.

## Test/Build Signals
Build requires `debugfs_noop_file_operations` and proxy operation symbols to match declarations in `internal.h`. Runtime signals include open/read/write returning `-ENOENT` or `-EIO` after removal, removal waiting for active users, lockdown denying non-read-only or mutable files, and typed files formatting/parsing values correctly.
