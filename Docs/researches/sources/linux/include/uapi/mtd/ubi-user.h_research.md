# Research: sources/linux/include/uapi/mtd/ubi-user.h

## Purpose
Defines the UBI control, UBI device, and UBI volume character-device ioctl ABI. It lets user space attach/detach MTD devices, create/remove/resize/rename volumes, update volume contents, map/unmap logical eraseblocks, query erase counters, set volume properties, and create/remove read-only block devices.

## Important APIs/Data Structures
- `UBI_IOCATT` and `UBI_IOCDET` operate on the UBI control device; `UBI_IOCMKVOL`, `UBI_IOCRMVOL`, `UBI_IOCRSVOL`, `UBI_IOCRNVOL`, `UBI_IOCRPEB`, `UBI_IOCSPEB`, and `UBI_IOCECNFO` operate on UBI device nodes.
- `UBI_IOCVOLUP`, `UBI_IOCEBER`, `UBI_IOCEBCH`, `UBI_IOCEBMAP`, `UBI_IOCEBUNMAP`, `UBI_IOCEBISMAP`, `UBI_IOCSETVOLPROP`, `UBI_IOCVOLCRBLK`, and `UBI_IOCVOLRMBLK` operate on volume nodes.
- `struct ubi_attach_req`, `ubi_mkvol_req`, `ubi_rsvol_req`, `ubi_rnvol_req`, `ubi_ecinfo_req`, `ubi_leb_change_req`, `ubi_map_req`, `ubi_set_vol_prop_req`, and `ubi_blkcreate_req` carry command data.
- `UBI_DYNAMIC_VOLUME`, `UBI_STATIC_VOLUME`, auto-number constants, max-name constants, and volume flag/property enums define valid request values.

## Control Flow
- Attach starts with a control-device ioctl naming an MTD device or number, after which volume management ioctls run against the resulting UBI device node.
- A volume update is a two-step protocol: issue `UBI_IOCVOLUP` with the expected byte count, then write exactly that many bytes to the volume.
- Atomic LEB change similarly arms the change with an ioctl and completes when user space writes the promised data.
- Rename supports batching several volume renames in one request for atomicity.

## Dependencies
- Includes `<linux/types.h>` and Linux ioctl encodings; operationally it sits above the MTD ABI.

## Integration Points
- Used by `ubiattach`, `ubidetach`, `ubimkvol`, `ubirmvol`, `ubiupdatevol`, and filesystems such as UBIFS through UBI-managed volume nodes.
- Integrates with MTD devices underneath and optional block-device exposure above UBI volumes.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- The comments note historical 32-bit ABI constraints for `UBI_IOCVOLUP`; changing encoded argument types would break existing programs.
- Reserved fields and padding must be zeroed or kernels may reject requests and future extensions may become ambiguous.
- Unmap and erase operations can have different persistence semantics across unclean reboot, so tools must choose the right operation for data safety.

## Test/Build Signals
- Build signal is successful compilation of UBI utilities against the header.
- Runtime signals include successful attach/detach, volume lifecycle operations, exact-size update completion, expected LEB mapping state, and valid erase-counter query results.

