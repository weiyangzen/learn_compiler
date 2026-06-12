# Research: sources/linux/drivers/s390/block/dasd_ioctl.c

## Purpose
`dasd_ioctl.c` implements DASD block-device ioctl handling and an exported `dasd_biodasdinfo()` helper. It provides administrative controls for enabling/disabling devices, quiescing/resuming I/O, aborting requests, formatting/checking formats, reading device information and profiles, channel measurement controls, ESE release-space operations, and PPRC copy-pair swap support.

## Important APIs/Data Structures
The public entry point is `dasd_ioctl()`, backed by command-specific helpers such as `dasd_ioctl_enable()`, `dasd_ioctl_disable()`, `dasd_ioctl_quiesce()`, `dasd_ioctl_resume()`, `dasd_ioctl_format()`, `dasd_ioctl_check_format()`, `dasd_ioctl_release_space()`, `dasd_ioctl_copy_pair_swap()`, and `__dasd_ioctl_information()`. `dasd_set_read_only()` changes disk and feature read-only state, while `dasd_biodasdinfo()` exposes DASD information to other kernel users.

The file uses UAPI structures including `format_data_t`, `format_check_t`, `dasd_information_t`, `dasd_information2_t`, and copy-pair structures. It relies heavily on `struct dasd_block`, `struct dasd_device`, and optional `struct dasd_discipline` callbacks.

## Control Flow
`dasd_ioctl()` validates that pointer-bearing commands received a nonzero argument, resolves the DASD device from the target `gendisk`, dispatches known ioctl numbers, and falls back to `base->discipline->ioctl` when a command is discipline-specific. Each helper enforces capability or device-state requirements before mutating DASD state or issuing discipline operations.

Formatting and release-space paths copy user data, validate format bounds against block geometry, call discipline callbacks, and account progress through format state. Information ioctls fill common DASD metadata and let the active discipline append device-specific fields. The function drops the DASD reference exactly once after dispatch.

## Dependencies
This file depends on the block layer, user-copy helpers, CCW/CMB APIs, DASD UAPI command definitions, and the private DASD discipline contract in `dasd_int.h`. Privileged operations depend on `CAP_SYS_ADMIN`.

## Integration Points
The `dasd_device_operations` block fops route user block-device ioctls here. Discipline files implement format, geometry, information, release-space, PPRC, and fallback ioctl callbacks. `dasd_genhd.c` and devmap helpers provide the disk-to-device lookup used by every command.

## Risks
Ioctl handling is user-facing ABI; command numbers, structure sizes, return codes, and privilege checks must stay compatible. Several operations deliberately allow low-level I/O while the block device is otherwise disabled for formatting, so state transitions around `DASD_STATE_BASIC` are subtle. User-copy length mismatches, stale geometry, or missing discipline callbacks can turn into data loss or misleading administrative status.

## Test/Build Signals
Build signals include UAPI structure compatibility and exported `dasd_biodasdinfo()` resolution. Runtime validation should cover unprivileged denial, enable/disable for `dasdfmt`, format and check-format flows, profile read/reset, CMB enable/disable/read-all, release-space and PPRC errors on unsupported disciplines, and correct `-ENOTTY` fallback for unknown commands.
