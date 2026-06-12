# Research: sources/linux/include/uapi/linux/nilfs2_api.h

## Purpose
This header defines the NILFS2 user space ioctl ABI. It lets tools inspect and manipulate checkpoints, snapshots, segment usage, virtual block mappings, disk block descriptors, cleaner operations, synchronization, resizing, allocation ranges, and segment usage updates.

## Important APIs/data structures
The core data structures describe the records exchanged through ioctl calls:

- `struct nilfs_cpinfo` reports checkpoint metadata, flags, checkpoint number, creation time, block increment, inode/block counts, and snapshot list linkage.
- `struct nilfs_suinfo` and `struct nilfs_suinfo_update` represent segment usage state and selective updates to last modification time, block count, and flags.
- `struct nilfs_cpmode` changes a checkpoint between `NILFS_CHECKPOINT` and `NILFS_SNAPSHOT`.
- `struct nilfs_argv` is the shared vector descriptor for bulk ioctl transfers. It carries a user-space pointer as `__u64`, element count, element size, flags, and starting index.
- `struct nilfs_period`, `struct nilfs_cpstat`, and `struct nilfs_sustat` describe checkpoint ranges and aggregate checkpoint/segment statistics.
- `struct nilfs_vinfo`, `struct nilfs_vdesc`, and `struct nilfs_bdesc` describe virtual block translation and block descriptors used by cleaner and metadata operations.

The ioctl API uses `NILFS_IOCTL_IDENT` (`'n'`) and request macros from `<linux/ioctl.h>`, including `NILFS_IOCTL_CHANGE_CPMODE`, `DELETE_CHECKPOINT`, `GET_CPINFO`, `GET_CPSTAT`, `GET_SUINFO`, `GET_SUSTAT`, `GET_VINFO`, `GET_BDESCS`, `CLEAN_SEGMENTS`, `SYNC`, `RESIZE`, `SET_ALLOC_RANGE`, and `SET_SUINFO`.

Helper macros generate inline flag accessors for checkpoint info, segment usage info, and segment usage update masks.

## Control flow
The header itself has only inline flag helpers, but the expected runtime flow is ioctl-oriented. User space opens a NILFS2 mount or device file descriptor, fills one of the ABI structs, and calls the corresponding `NILFS_IOCTL_*`. Bulk reads and read/write translation calls use `struct nilfs_argv` to point the kernel at arrays of records such as `nilfs_cpinfo`, `nilfs_suinfo`, `nilfs_vinfo`, or descriptor structures. Cleaner flows gather segment and block descriptors, then pass multiple argv vectors to `NILFS_IOCTL_CLEAN_SEGMENTS`.

The inline helpers provide local bit tests or bit mutations before or after the ioctl. They do not validate object lifetime, array sizing, or pointer safety.

## Dependencies
This header includes `<linux/types.h>` for fixed-width UAPI integer types and `<linux/ioctl.h>` for `_IOR`, `_IOW`, and `_IOWR`. It is closely paired with `nilfs2_ondisk.h`, but it intentionally describes the user-facing ioctl ABI rather than raw on-disk little-endian structures.

## Integration points
The direct integration point is the NILFS2 filesystem ioctl handler. User space tools such as checkpoint managers, snapshot tools, garbage collectors, resizers, and status utilities depend on these structures and ioctl ids. The API also bridges to the on-disk metadata model: checkpoint numbers, segment numbers, virtual block numbers, and disk block descriptors correspond to checkpoint file, segment usage file, DAT, and block mapping state.

## Risks
`struct nilfs_argv::v_base` is a user pointer stored in a 64-bit integer, so 32-bit compatibility, pointer validation, element size checks, and copy boundaries are important. The ioctl numbers and struct layouts are ABI-stable; changing field order, size, or padding would break existing user space. Bulk cleaner operations combine several arrays, which raises consistency risks if user space provides mismatched counts, stale checkpoint ranges, or descriptors from a different filesystem state.

Flag helper macros use bit positions from enums, so inserting enum values in the middle would change meaning. Several operations mutate filesystem metadata, especially checkpoint deletion, checkpoint mode changes, cleaning, resizing, allocation range selection, and segment usage updates, so callers need privilege and careful validation in the implementation.

## Test/build signals
Build signals include successful user-space compilation with only UAPI headers and stable ioctl request numbers across architectures. Useful runtime tests exercise each ioctl with valid and invalid struct sizes, empty and populated `nilfs_argv` arrays, 32-bit compatibility paths, snapshot/checkpoint transitions, cleaner descriptor flows, resize boundaries, and rejected invalid segment usage updates.
