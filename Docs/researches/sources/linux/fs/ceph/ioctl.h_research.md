# Research: sources/linux/fs/ceph/ioctl.h

## Purpose
- Defines the user-visible CephFS ioctl ABI for layout management, object data-location lookup, lazy I/O, and forced synchronous I/O.
- Documents how file layouts and directory layout policies affect object striping and data-pool selection.

## Important APIs/Data Structures
- Defines `CEPH_IOCTL_MAGIC` as `0x97`.
- ABI struct `ceph_ioctl_layout` carries `stripe_unit`, `stripe_count`, `object_size`, `data_pool`, and obsolete `preferred_osd`.
- ABI struct `ceph_ioctl_dataloc` carries input `file_offset` plus output object offset/number/size/name, block offset/size, OSD id, and OSD address.
- Ioctl constants are `CEPH_IOC_GET_LAYOUT`, `CEPH_IOC_SET_LAYOUT`, `CEPH_IOC_SET_LAYOUT_POLICY`, `CEPH_IOC_GET_DATALOC`, `CEPH_IOC_LAZYIO`, and `CEPH_IOC_SYNCIO`.

## Control Flow
- The header has no runtime control flow; it defines encoded ioctl numbers using `_IOR`, `_IOW`, `_IOWR`, and `_IO`.
- Userspace passes these command numbers to `ioctl(2)`, and `ioctl.c` dispatches them in `ceph_ioctl`.

## Dependencies
- Includes `linux/ioctl.h` for ioctl encoding macros and `linux/types.h` for fixed-width ABI types.
- Uses `struct sockaddr_storage` in `ceph_ioctl_dataloc`, so ABI consumers must have the kernel-visible socket address type available through included headers.

## Integration Points
- Shared ABI between CephFS kernel implementation and userspace tools or applications that inspect layouts or data placement.
- `ioctl.c` consumes these definitions directly when copying data to/from userspace and building MDS or OSD-map operations.
- Layout fields mirror Ceph file-layout protocol concepts that are stored in `struct ceph_inode_info`.

## Risks
- ABI layout is stable and architecture-sensitive; field type or order changes would break existing userspace, which is why fixed-width 64-bit fields are used for alignment.
- `preferred_osd` is obsolete and always returned as `-1`; new code should not rely on setting it.
- `CEPH_IOC_SET_LAYOUT_POLICY` and `CEPH_IOC_SYNCIO` use the same command ordinal with different direction/type encodings, which is legal but easy to confuse in manual audits.
- `object_name` has a fixed 64-byte buffer, so implementation must keep generated names bounded and null-terminated.

## Test/Build Signals
- Build signal is successful inclusion by both kernel implementation and any in-tree users without ABI type conflicts.
- ABI tests should verify ioctl numbers, struct sizes/offsets on supported architectures, and round-trip behavior through `ceph_ioctl`.
