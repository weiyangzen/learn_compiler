# Research: sources/linux/include/uapi/linux/hdreg.h

## Purpose
This header defines legacy IDE/ATA disk command, taskfile, geometry, identity, and ioctl-related UAPI structures and constants. It is the public compatibility surface for tools that issue ATA commands or inspect drive geometry and capabilities through older HDIO interfaces.

## Important APIs and Data Structures
It defines taskfile register types, `ide_reg_valid_s`, `ide_task_request_s`, `ide_ioctl_request_s`, `hd_drive_cmd_hdr`, `hd_drive_task_hdr`, `hd_drive_hob_hdr`, taskfile data-direction flags, many `WIN_*` ATA command codes, `SMART_*` subcommands, feature/security constants, and disk geometry/identity structures such as `hd_geometry` and `hd_driveid`.

## Control Flow
User space prepares command/taskfile headers, sets valid register masks and data direction, and passes them through the block device HDIO ioctl path. The kernel/device returns status, error registers, data buffers, geometry, or identity information depending on the command.

## Dependencies
It includes `<linux/types.h>` for UAPI integer types and embeds hardware-defined ATA values directly.

## Integration Points
The header integrates with block device ioctl handling, legacy IDE tooling, ATA identify parsing, and SMART/security/feature management utilities.

## Risks
This ABI can send low-level drive commands. Wrong taskfile flags, 28-bit versus 48-bit command selection, SMART magic values, or buffer lengths can fail commands or risk device state. Many definitions are legacy and must remain layout-compatible.

## Test and Build Signals
Build signals include legacy disk tools compiling against the header. Runtime signals include successful geometry/identify queries, SMART reads, feature commands returning expected status, and safe rejection of unsupported or malformed taskfile requests.
