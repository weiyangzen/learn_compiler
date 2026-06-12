# Research: sources/linux/drivers/message/fusion/mptctl.h

## Purpose

`mptctl.h` defines the user/kernel ABI for the Fusion MPT misc ioctl device. It names `/dev/mptctl`, assigns ioctl command numbers, and declares the payload structures used by user-space management tools for firmware transfer, MPI passthrough, adapter/target/event queries, diagnostic reset, cached firmware replacement, and HP/Compaq compatibility information calls.

## Important APIs and Data Structures

- `MPT_MISCDEV_BASENAME` and `MPT_MISCDEV_PATHNAME` define the misc-device name and canonical path.
- `MPT_MAGIC_NUMBER` is the ioctl magic byte used for MPT commands.
- Public ioctl numbers include `MPTRWPERF`, `MPTFWDOWNLOAD`, `MPTCOMMAND`, `MPTIOCINFO`, `MPTTARGETINFO`, `MPTTEST`, `MPTEVENTQUERY`, `MPTEVENTENABLE`, `MPTEVENTREPORT`, `MPTHARDRESET`, and `MPTFWREPLACE`.
- Compat-only ioctl structures `mpt_fw_xfer32` and `mpt_ioctl_command32` replace user pointers with `u32`.
- `mpt_ioctl_header` is the common header with `iocnum`, `port`, and `maxDataSize`.
- `mpt_fw_xfer` passes firmware image length and user buffer pointer.
- IOC info revisions preserve backward compatibility: `mpt_ioctl_iocinfo_rev0`, `_rev1`, and current `mpt_ioctl_iocinfo` differ by PCI info fields and segment id.
- `mpt_ioctl_targetinfo` returns packed target entries with target id, bus, and LUN fields.
- Event structs declare query, enable, and variable-length report payloads.
- `mpt_ioctl_command` is the general passthrough request with reply/data/sense user pointers, size fields, SGE offset, timeout, and embedded variable MPI frame.
- `mpt_ioctl_replace_fw` carries a variable replacement firmware image.
- HP compatibility structs include `hp_header_t`, `hp_host_info_t`, `hp_host_info_rev0_t`, and `hp_target_info_t` plus status, bus width, and speed constants.

## Control Flow

This header is declarative; its layout controls how `mptctl.c` dispatches and copies ioctl payloads. The expected sequence is that user space fills `mpt_ioctl_header.iocnum`, optionally `port`, and `maxDataSize` for read-style calls. `mptctl.c` copies the fixed header first to locate the IOC, then copies the command-specific structure, validates size/revision where needed, fills or consumes the payload, and copies results back to the user buffer. For passthrough commands, the variable MPI frame begins at `MF[1]` and the first SGE is described by `dataSgeOffset`.

## Dependencies

The header depends on ioctl encoding macros, kernel `__user` annotations when compiled in kernel context, and `CONFIG_COMPAT` for 32-bit structures. User-space builds get a local `MPT_IOCTL_EVENTS` typedef when `__KERNEL__` is not defined. The actual MPI payload embedded in `mpt_ioctl_command.MF` is interpreted using the MPI headers included indirectly by the driver.

## Integration Points

- `mptctl.c` is the direct implementation of every ioctl number and structure in this header.
- `mptbase.h` provides the kernel-side `MPT_IOCTL_EVENTS` definition and event-log storage used by event reporting.
- User-space management tools must preserve these exact layouts, including old IOC info revisions and HP compatibility structures.
- Compat translation in `mptctl.c` relies on the field ordering of the 32-bit variants matching the native structs except for pointer width.

## Risks

- This is a stable ABI surface; changing structure size, field order, ioctl numbers, or pointer semantics can break existing tools.
- The variable-length single-element array pattern (`targetInfo[1]`, `eventData[1]`, `newImage[1]`, `MF[1]`) requires careful `maxDataSize` validation by implementations.
- Architecture alignment is explicitly called out for IA64/SPARC and old IOC info revisions; parser or refactor work must preserve padding-sensitive behavior.
- `struct mpt_ioctl_eventquery` contains a duplicated `eventTypes` field in this snapshot, which is a source anomaly relevant to compiler research.
- The passthrough ABI allows user pointers for multiple buffers, so implementation validation is critical.

## Test and Build Signals

- Compile kernel and user-space consumers to verify `__user`, `CONFIG_COMPAT`, and non-kernel typedef branches.
- ABI tests should compare `sizeof()` for current and legacy IOC info structures and HP host-info revisions.
- Ioctl dispatch tests should confirm `_IOC_SIZE(cmd)` correctly selects IOC info revision and HP host-info revision.
- Compat tests should exercise `MPTFWDOWNLOAD32` and `MPTCOMMAND32` with 32-bit pointer fields.
