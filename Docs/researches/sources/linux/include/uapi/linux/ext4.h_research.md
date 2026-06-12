# Research: sources/linux/include/uapi/linux/ext4.h

## Purpose
This header defines ext4-specific ioctl ABI for versioning, online resize, extent movement, checkpointing, UUID access, superblock tuning, shutdown, and extent status cache reporting.

## Important APIs/Data Structures
Important ioctls include `EXT4_IOC_GETVERSION`, `EXT4_IOC_SETVERSION`, `EXT4_IOC_GROUP_EXTEND`, `EXT4_IOC_GROUP_ADD`, `EXT4_IOC_MOVE_EXT`, `EXT4_IOC_RESIZE_FS`, `EXT4_IOC_CHECKPOINT`, `EXT4_IOC_GETFSUUID`, `EXT4_IOC_SETFSUUID`, and superblock tuning ioctls. Structures include `struct fsuuid`, `struct move_extent`, `struct ext4_new_group_input`, and `struct ext4_tune_sb_params`. Flags include state bits, checkpoint mode bits, shutdown mode bits, `EXT4_TUNE_FL_*`, and `EXT4_FIEMAP_EXTENT_HOLE`.

## Control Flow
The header describes ioctl-driven control paths: userspace fills a structure, invokes an ext4 ioctl, and receives modified fields for operations such as moved extent length, UUID contents, or extent status cache data.

## Dependencies
It includes `linux/fiemap.h`, `linux/fs.h`, `linux/ioctl.h`, and `linux/types.h`, reusing generic filesystem ioctl definitions where possible.

## Integration Points
It integrates with e2fsprogs, online resize tools, defragmentation/move-extent utilities, checkpoint/shutdown tests, and generic FIEMAP consumers.

## Risks
Many structs are persistent ABI with padding and compat variants. The `GETFSUUID` and `SETFSUUID` macros share command number 44 with different directions, so call direction and buffer shape matter. Tuning flags must be validated to avoid unintended superblock feature edits.

## Test/Build Signals
Build signals include ioctl macro compilation and compat builds. Runtime tests should cover ext4 ioctls on mounted test filesystems, invalid flag rejection, 32-bit compat calls, FIEMAP cache output, and fsck/tune2fs interoperability.
