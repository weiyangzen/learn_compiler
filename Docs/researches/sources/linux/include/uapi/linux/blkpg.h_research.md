# Research: sources/linux/include/uapi/linux/blkpg.h

## Purpose
`blkpg.h` defines the legacy block partition-table management ioctl ABI. It exposes the `BLKPG` ioctl command, operation identifiers for adding, deleting, and resizing partitions, and the request/data structures used to pass partition geometry.

## Important APIs/data structures
- `BLKPG` is `_IO(0x12,105)`, the entry ioctl for partition table operations.
- `struct blkpg_ioctl_arg`:
  - `op` selects the subfunction.
  - `flags` is available for operation flags.
  - `datalen` gives the size of the pointed-to data.
  - `data` is a `void __user *` pointer to operation-specific payload.
- Operation values:
  - `BLKPG_ADD_PARTITION`
  - `BLKPG_DEL_PARTITION`
  - `BLKPG_RESIZE_PARTITION`
- `struct blkpg_partition`:
  - `start` and `length` are byte offsets/lengths.
  - `pno` identifies the partition number.
  - `devname[64]` and `volname[64]` are present but documented as unused/ignored.

## Control flow
The expected ioctl flow is:
- User space fills `struct blkpg_ioctl_arg` with an operation and pointer to `struct blkpg_partition`.
- The block ioctl handler receives `BLKPG`, validates `op`, `datalen`, and `data`, then dispatches add/delete/resize logic.
- Add and resize operations use `start`, `length`, and `pno`; delete primarily uses `pno`.
- The fixed name fields travel through the ABI but are not used for current behavior.

## Dependencies
- Includes `linux/compiler.h` for the `__user` annotation.
- Includes `linux/ioctl.h` for `_IO`.
- Uses native C `int`, `long long`, and pointer fields in exported structures.

## Integration points
- Integrates with block-device ioctl handling for partition table updates.
- Used by user-space disk/partition management tools that need to notify the kernel about partition changes.
- Coordinates with the kernel partition registry for creating, deleting, or resizing in-memory partition devices.

## Risks
- `struct blkpg_ioctl_arg` contains a native pointer, so compat handling is required for 32-bit user space on 64-bit kernels.
- `start` and `length` are byte units, unlike many block interfaces that use 512-byte sectors; unit confusion can corrupt partition definitions.
- `devname` and `volname` are ignored despite being present; user space should not rely on them.
- `datalen` must be checked before dereferencing `data`.
- Partition operations can race with open block devices or mounted filesystems if the implementation does not enforce appropriate checks.

## Test/build signals
- Compile tests should verify `__user` resolves through `linux/compiler.h`.
- ABI tests should check structure sizes and offsets on native and compat ABIs.
- Functional tests should cover add, delete, resize, invalid `op`, short `datalen`, invalid pointer, negative or unaligned geometry, and busy partitions.
- Regression tests should confirm `devname` and `volname` do not affect behavior.
