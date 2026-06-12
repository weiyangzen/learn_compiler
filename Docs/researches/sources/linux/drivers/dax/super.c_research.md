# Research: sources/linux/drivers/dax/super.c

## Purpose

This file implements the generic DAX core object, exported DAX operations, and the pseudo-filesystem/inode infrastructure that backs all dax devices. It owns dax-device allocation, liveness, host lookups, holder arbitration, cache-flush helpers, and the character-device inode lifecycle shared by all DAX frontends.

## Important APIs/Data Structures

- `struct dax_device` is the anchor object containing the inode, cdev, ops, flags, holder state, and driver-private pointer.
- Core exported operations include `dax_direct_access()`, `dax_copy_from_iter()`, `dax_copy_to_iter()`, `dax_zero_page_range()`, `dax_recovery_write()`, `dax_holder_notify_failure()`, `dax_flush()`, `dax_set_ops()`, `alloc_dax()`, `put_dax()`, `kill_dax()`, and `run_dax()`.
- Holder and host helpers include `fs_dax_get_by_bdev()`, `fs_dax_get()`, `fs_put_dax()`, `dax_add_host()`, and `dax_remove_host()`.
- Pseudo-fs plumbing uses `dax_fs_type`, `dax_alloc_inode()`, `dax_dev_get()`, and `dax_core_init()`.

## Control Flow

- `subsys_initcall(dax_core_init)` creates the dax pseudo-filesystem, allocates the character-device major range, and registers the DAX bus via `dax_bus_init()`.
- Producers call `alloc_dax()` to obtain a `dax_device`; consumers later activate or deactivate it through `run_dax()` and `kill_dax()`, with SRCU protecting against teardown races.
- Frontend drivers install dax operations and access the shared inode/cdev via `dax_inode()` and `inode_dax()`.
- Filesystem holders can exclusively claim a dax device using `fs_dax_get()` or `fs_dax_get_by_bdev()`, and failures are reported back through `dax_holder_notify_failure()`.

## Dependencies

- Core inode/superblock infrastructure, SRCU, cdev, MM copy helpers, optional block-device support, and DAX public headers.
- Private DAX declarations from `dax-private.h` and bus declarations from `bus.h`.

## Integration Points

- Every DAX frontend (`device.c`, `fsdev.c`, `kmem.c`, PMEM, HMEM, CXL`) uses this file’s allocation and liveness helpers.
- Filesystems and block mappings interact through the holder APIs and direct-access operations.

## Risks

- Liveness is intentionally split between a flag and an SRCU grace period; bypassing that discipline can race faults or writes against teardown.
- Holder arbitration is exclusive and cross-subsystem, so mistakes here can let a filesystem and another consumer believe they both own the same dax device.
- The file is foundational: subtle bugs propagate into every DAX backend.

## Test/Build Signals

- Build signal: the entire DAX stack depends on successful `subsys_initcall(dax_core_init)` registration and the exported symbol set from this file.
- Runtime signal: stable dax-device allocation, correct holder exclusivity, valid direct-access operations, and clean teardown/rebind behavior are the strongest indicators that the core is sound.

