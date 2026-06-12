# Research: sources/linux/include/uapi/linux/psp-sfs.h

## Purpose
Defines AMD PSP Secure Firmware Service ioctls for firmware version query and package update.

## Important APIs/Data Structures
`TEE_EXT_CMD_BUFFER_SIZE`, `struct sfs_user_get_fw_versions`, `struct sfs_user_update_package`, return-code constants, `SFSIOCFWVERS`, and `SFSIOCUPDATEPKG` form the exported ABI.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 2 ioctl-style command encodings. Representative structs: `sfs_user_get_fw_versions`, `sfs_user_update_package`. Representative enums: none found in this header. Representative macros: `__PSP_SFS_USER_H__`, `PAYLOAD_NAME_SIZE`, `TEE_EXT_CMD_BUFFER_SIZE`, `SFS_IOC_TYPE`, `SFSIOCFWVERS`, `SFSIOCUPDATEPKG`.

## Control Flow
Userspace sends a firmware-version query buffer or an update package descriptor to the SFS driver; the driver forwards the request to firmware and copies back the result blob or status.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. Direct includes: `linux/types.h`. Include guard: `__PSP_SFS_USER_H__`. Representative ioctl commands: `SFSIOCFWVERS`, `SFSIOCUPDATEPKG`.

## Integration Points
Used by AMD firmware maintenance utilities and PSP/SFS kernel driver code.

## Risks
Update-package pointers and sizes are sensitive. The 4096-byte blob size and return-code mapping are ABI, and firmware-update failure handling must avoid partial or ambiguous state.

## Test/Build Signals
Signals include SFS driver build coverage, ioctl compile tests, version-query smoke tests, invalid package-size rejection, and hardware-backed update-path validation where available.
