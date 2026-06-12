# Research: sources/linux/include/uapi/sound/scarlett2.h

## Purpose
This UAPI header defines Focusrite Scarlett Gen 2/related hwdep ioctl controls for protocol version discovery, device reboot, flash segment selection/erase, and erase-progress reporting.

## Important APIs/Data Structures
Version constants form `SCARLETT2_HWDEP_VERSION`, with extraction macros for major/minor/subminor. Ioctls are `SCARLETT2_IOCTL_PVERSION`, `REBOOT`, `SELECT_FLASH_SEGMENT`, `ERASE_FLASH_SEGMENT`, and `GET_ERASE_PROGRESS`. `scarlett2_flash_segment_erase_progress` returns progress state.

## Control Flow
Userspace checks protocol version, selects either settings or firmware flash segment, requests erase, and polls erase progress before subsequent update activity.

## Dependencies
The file depends on `<linux/types.h>` and `<linux/ioctl.h>` for fixed-width types and ioctl encoding.

## Integration Points
It integrates with the ALSA USB mixer/hwdep driver for Scarlett devices and firmware/update utilities that need controlled flash access.

## Risks
Flash operations are destructive if segment IDs are mishandled. Version mismatch can cause userspace to issue unsupported control operations. Progress polling must handle long-running erase activity.

## Test/Build Signals
Build signals are UAPI compilation and ioctl macro availability. Runtime signals include matching protocol version, valid segment selection, erase progress reaching completion, and driver rejection of invalid segment IDs.
