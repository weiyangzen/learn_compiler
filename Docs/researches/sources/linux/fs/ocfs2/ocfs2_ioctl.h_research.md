# Research: sources/linux/fs/ocfs2/ocfs2_ioctl.h

## Purpose
`ocfs2_ioctl.h` defines OCFS2 userspace ioctl ABI structures and command numbers. It covers XFS-compatible space reservation command shapes, online resize group input, reflink arguments, batched filesystem info requests, and extent movement/defragmentation requests.

## Important APIs/Data Structures
- `struct ocfs2_space_resv` carries `l_type`, `l_whence`, `l_start`, `l_len`, owner ids, and padding for reservation/free/allocation style ioctls.
- `OCFS2_IOC_ALLOCSP`, `OCFS2_IOC_FREESP`, `OCFS2_IOC_RESVSP`, `OCFS2_IOC_UNRESVSP`, and 64-bit variants define the space ioctl command numbers. Comments note that `ALLOCSP*` and `FREESP*` are included for completeness but not supported.
- `struct ocfs2_new_group_input` supports online resize/group addition with group block number, cluster counts, free counts, and chain.
- `struct reflink_arguments` passes old/new path user pointers and preserve flag for reflink.
- `struct ocfs2_info` and `struct ocfs2_info_request` implement a batched info ioctl envelope, with request-specific structures for cluster size, block size, max slots, label, UUID, feature flags, journal size, free inode stats, and free fragmentation stats.
- `enum ocfs2_info_type` defines info request codes.
- `struct ocfs2_move_extents` carries byte ranges, physical goal, threshold, flags, and output movement results for extent movement.

## Control Flow
The header has no executable control flow. Runtime ioctl handling code receives these ABI structures from userspace, checks command numbers and request codes, fills output fields, and sets `OCFS2_INFO_FL_FILLED` or `OCFS2_INFO_FL_ERROR` for info requests.

## Dependencies
It depends on ioctl encoding macros (`_IOW`, `_IOR`), fixed-width Linux integer typedefs, and constants from `ocfs2_fs.h` such as `OCFS2_VOL_UUID_LEN`, `OCFS2_MAX_VOL_LABEL_LEN`, and `OCFS2_MAX_SLOTS`.

## Integration Points
- Included by `ocfs2.h`, making the ioctl ABI visible to OCFS2 kernel code.
- The actual ioctl implementation should use these structures to copy data to/from userspace and to preserve command-number compatibility.
- Userspace tools depend on this header’s exact layout for resize, reflink, info, reservation, and extent movement features.

## Risks
- This is userspace ABI; structure layout, packing, field sizes, command numbers, and semantics must remain stable.
- Several fields carry userspace pointers as `__u64`; ioctl handlers must validate and copy safely on 32-bit and 64-bit tasks.
- Info batching uses arrays of request pointers, so bounds checking against `OCFS2_INFO_MAX_REQUEST` and per-request `ir_size` is critical.
- Flags distinguish input hints from kernel-filled status; handlers must not trust unknown or stale flags blindly.

## Test/Build Signals
- Build signals include ioctl implementation compilation against these command numbers and structures.
- Runtime signals include successful `OCFS2_IOC_INFO` requests for each info type, resize group operations, reflink argument copying, extent movement with correct output lengths/flags, rejection of unsupported space commands, and compatibility tests across 32-bit/64-bit userspace.
