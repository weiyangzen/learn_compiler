# Research: sources/linux/drivers/staging/greybus/greybus_firmware.h

## Purpose
`greybus_firmware.h` defines the userspace ioctl ABI for Greybus Firmware Management. It is the contract used by applications to query interface/backend firmware, request firmware load/update, configure timeout, and trigger mode switch.

## Important APIs/Data Structures
- Firmware tag max size: `GB_FIRMWARE_U_TAG_MAX_SIZE`.
- Load methods: UniPro and internal.
- Load status, backend firmware status, and backend version status constants.
- Ioctl structs: `fw_mgmt_ioc_get_intf_version`, `fw_mgmt_ioc_get_backend_version`, `fw_mgmt_ioc_intf_load_and_validate`, and `fw_mgmt_ioc_backend_fw_update`.
- Ioctls: `FW_MGMT_IOC_GET_INTF_FW`, `GET_BACKEND_FW`, `INTF_LOAD_AND_VALIDATE`, `INTF_BACKEND_FW_UPDATE`, `SET_TIMEOUT_MS`, and `MODE_SWITCH`.

## Control Flow
This header has no executable control flow. It defines packed request/response layouts and ioctl numbers consumed by `fw-management.c`.

## Dependencies
It includes `<linux/ioctl.h>` and `<linux/types.h>`.

## Integration Points
- `fw-management.c` copies these structs to/from userspace and maps UAPI method/status fields to Greybus protocol operations.
- Userspace tools must use these exact packed layouts and command numbers.

## Risks
- Tag buffers are fixed at 10 bytes; callers must provide null-terminated tags that fit implementation expectations.
- Packed structs and ioctl numbers are ABI-stable constraints.
- Several status spaces use overlapping numeric values with different meanings, so userspace must interpret status in the context of the ioctl used.

## Test/Build Signals
- Header self-containment should be checked for UAPI builds.
- ABI tests should verify struct sizes, ioctl encoding, and compatibility on 32-bit and 64-bit userspace.
