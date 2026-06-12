# Research: sources/linux/include/uapi/linux/raid/md_u.h

## Purpose
Defines the userspace ioctl ABI between RAID management tools and the Linux MD driver.

## Important APIs/Data Structures
Exports MD version constants, ioctl commands for status, configuration, and usage (`RAID_VERSION`, `GET_ARRAY_INFO`, `ADD_NEW_DISK`, `RUN_ARRAY`, `STOP_ARRAY`, and others), partition minor shift, RAID level constants, and payload structs `mdu_version_t`, `mdu_array_info_t`, `mdu_disk_info_t`, `mdu_start_info_t`, `mdu_bitmap_file_t`, and `mdu_param_t`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `mdu_version_s`, `mdu_array_info_s`, `mdu_disk_info_s`, `mdu_start_info_s`, `mdu_bitmap_file_s`, `mdu_param_s`. Representative enums: none found in this header. Representative macros: `_UAPI_MD_U_H`, `MD_MAJOR_VERSION`, `MD_MINOR_VERSION`, `MD_PATCHLEVEL_VERSION`, `RAID_VERSION`, `GET_ARRAY_INFO`, `GET_DISK_INFO`, `RAID_AUTORUN`, `GET_BITMAP_FILE`, `CLEAR_ARRAY`, `ADD_NEW_DISK`, `HOT_REMOVE_DISK`, `SET_ARRAY_INFO`, `SET_DISK_INFO`, `WRITE_RAID_INFO`, `UNPROTECT_ARRAY`.

## Control Flow
Tools such as mdadm issue status ioctls to inspect arrays, configuration ioctls to add/remove/set disks and bitmap files, and usage ioctls to run, stop, or restart arrays.

## Dependencies
Relies on MD ioctl magic from the surrounding MD UAPI environment and standard ioctl encoding macros available to exported headers. Include guard: `_UAPI_MD_U_H`. Representative ioctl commands: `RAID_VERSION`, `GET_ARRAY_INFO`, `GET_DISK_INFO`, `RAID_AUTORUN`, `GET_BITMAP_FILE`, `CLEAR_ARRAY`, `ADD_NEW_DISK`, `HOT_REMOVE_DISK`, `SET_ARRAY_INFO`, `SET_DISK_INFO`, `WRITE_RAID_INFO`, `UNPROTECT_ARRAY`, `PROTECT_ARRAY`, `HOT_ADD_DISK`, `SET_DISK_FAULTY`, `HOT_GENERATE_ERROR`.

## Integration Points
Used by mdadm, kernel MD ioctl handlers, RAID autorun, hot-add/remove flows, bitmap management, and clustered MD acknowledgement paths.

## Risks
Old RAID tools depend on these command numbers and struct layouts. The bitmap pathname buffer is large, and ioctl direction/type mismatches or level sentinel changes would break management tooling.

## Test/Build Signals
Signals include mdadm compile/runtime compatibility, ioctl number checks, array lifecycle tests, hot-add/remove tests, bitmap-file tests, and compat-mode ioctl coverage.
