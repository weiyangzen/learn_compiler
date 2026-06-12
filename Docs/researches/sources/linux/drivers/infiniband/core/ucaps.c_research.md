# Research: sources/linux/drivers/infiniband/core/ucaps.c

## Purpose

`ucaps.c` manages RDMA user capability character devices under `/dev/infiniband`. Drivers create named root-only capability devices, userspace passes their file descriptors back to the kernel, and `ib_get_ucaps()` converts those FDs into a bitmask of granted RDMA user capability types.

## Important APIs/Data Structures

- `struct ib_ucap` wraps a `cdev`, `device`, and `kref`.
- `ucaps_list[RDMA_UCAP_MAX]` stores active capability devices by enum index.
- `ucap_names[]` maps supported capability types to device names.
- `ib_create_ucap()` creates or references a capability character device.
- `ib_remove_ucap()` drops a reference and removes the device when the count reaches zero.
- `ib_get_ucaps()` maps an array of FDs to an output capability bitmask.
- `ib_cleanup_ucaps()` unregisters the class and character-device region at module cleanup.

## Control Flow

`ib_create_ucap()` validates the type, lazily registers the `infiniband_ucaps` class and char-device range, reuses an existing device by incrementing its kref, or allocates and registers a new `cdev`/`device` pair. Device nodes are named `infiniband/<ucap_name>` and default to mode `0600`.

`ib_remove_ucap()` looks up the type, drops its kref, and on final put removes the cdev/device and clears the list slot. `ib_get_ucaps()` locks the global mutex, translates each FD to an inode `dev_t`, matches it against active ucap devices, and ORs the matching enum bit into `idx_mask`.

## Dependencies

- Kernel class, device, cdev, file, inode, kref, mutex, and char-device allocation APIs.
- Public capability enum definitions from `<rdma/ib_ucaps.h>`.
- Device-node creation via the class `.devnode` callback.

## Integration Points

Provider drivers call `ib_create_ucap()` when a capability should be exposed and `ib_remove_ucap()` when it is no longer available. Uverbs or driver command paths can call `ib_get_ucaps()` on userspace-supplied FDs to verify that the caller opened the required capability device.

## Risks

- Type validation only rejects `type >= RDMA_UCAP_MAX`; callers should avoid enum values below `RDMA_UCAP_FIRST` unless intentionally supported.
- `ib_get_ucaps()` accepts any FD whose inode `i_rdev` matches an active ucap device, so stale device numbers must not remain after removal.
- Cleanup warns if any ucap remains registered, meaning drivers must balance create/remove references before module teardown.
- The global mutex serializes all operations; long FD arrays can hold it while calling `fget()` repeatedly.

## Test/Build Signals

- Build signals include exported `ib_create_ucap()` and `ib_remove_ucap()` resolving for providers.
- Runtime tests should create each supported ucap, check `/dev/infiniband/<name>` mode and existence, pass valid and invalid FDs to `ib_get_ucaps()`, and verify bitmask output.
- Reference tests should call create multiple times for the same type and require the same number of removes before device disappearance.
- Module cleanup should run without `WARN_ON(ucaps_list[i])`.
