# Research: sources/linux/drivers/scsi/scsi_ioctl.c

## Purpose

`scsi_ioctl.c` implements generic SCSI ioctl handling for SCSI devices. It supports modern `SG_IO` passthrough, deprecated `SCSI_IOCTL_SEND_COMMAND`, selected CD-ROM packet commands, host/device identification ioctls, medium removal locking, start/stop commands, SG timeout/reserved-size settings, and dispatch to low-level driver ioctl callbacks.

It also enforces passthrough command permissions for unprivileged users and handles native versus compat userspace layouts for SG and CD-ROM command structures.

## Important APIs and Data Structures

- `scsi_ioctl()` is the main exported dispatcher for SCSI device ioctls.
- `scsi_ioctl_block_when_processing_errors()` is an exported pre-check used by callers to block or fail ioctls while error recovery is active.
- `scsi_set_medium_removal()` sends ALLOW MEDIUM REMOVAL and updates `sdev->locked`.
- `scsi_cmd_allowed()` gates SCSI CDB opcodes based on `CAP_SYS_RAWIO` and whether the device was opened for write.
- `get_sg_io_hdr()` and `put_sg_io_hdr()` copy `struct sg_io_hdr` between userspace and kernel, including compat conversion.
- `sg_io()` builds and executes a blk-mq passthrough request from an SG_IO header.
- `sg_scsi_ioctl()` implements the deprecated `SCSI_IOCTL_SEND_COMMAND` path.
- `scsi_cdrom_send_packet()` adapts `struct cdrom_generic_command` to SG_IO.

Key data structures include `struct scsi_device`, `struct request_queue`, `struct request`, `struct scsi_cmnd`, `struct sg_io_hdr`, `struct scsi_ioctl_command`, `struct cdrom_generic_command`, and compat equivalents.

## Control Flow

Simple ioctls dispatch directly from `scsi_ioctl()`: version reporting, SG timeout and reserved-size get/set, emulated-host reporting, ID/LUN construction, bus number, host probe text, door lock/unlock, test unit ready, start/stop unit, PCI device name, and reset.

`SG_IO` handling calls `get_sg_io_hdr()`, then `sg_io()`, then `put_sg_io_hdr()`. `sg_io()` validates the interface id and transfer length, derives request direction, allocates a passthrough request with `scsi_alloc_request()`, copies and validates the user CDB through `scsi_fill_sghdr_rq()`, maps user data with `blk_rq_map_user_io()`, executes synchronously with `blk_execute_rq()`, records duration, copies result and sense fields back into the SG header through `scsi_complete_sghdr_rq()`, unmaps the user bio, and frees the request.

The deprecated `SCSI_IOCTL_SEND_COMMAND` path reads input/output lengths and opcode from userspace, caps transfers at one page, allocates a kernel buffer and request, copies the CDB and input payload, checks permissions, sets legacy timeouts and retry counts for special opcodes, maps the kernel buffer, executes the request, and returns either status/sense or output data.

CD-ROM packet handling copies a native or compat `cdrom_generic_command`, converts its direction and timeout to an SG_IO header, runs `sg_io()`, and copies updated status/residual data back.

Internal helper commands such as medium removal and start/stop use `ioctl_internal_command()`, which calls `scsi_execute_cmd()` and interprets sense data for removable-media state.

## Dependencies

This file depends on userspace copy helpers, Linux capabilities, block request mapping/execution APIs, SG and CD-ROM ioctl ABI definitions, SCSI command/status constants, `scsi_execute_cmd()` and `scsi_alloc_request()` from `scsi_lib.c`, error blocking from `scsi_error.c`, reset handling from the SCSI ioctl reset path, and logging helpers from `scsi_logging.h`.

Compat support is conditional on `CONFIG_COMPAT`.

## Integration Points

- Upper-level SCSI block and character device drivers call `scsi_ioctl()` to handle common ioctls for their `struct scsi_device`.
- Low-level drivers can receive unrecognized commands through `hostt->ioctl` or `hostt->compat_ioctl`.
- `SG_SCSI_RESET` dispatches into error-handling reset code.
- Passthrough requests enter the same blk-mq and SCSI completion machinery as other driver requests but are marked as driver in/out operations.
- Permission policy in `scsi_cmd_allowed()` is shared by SG_IO and deprecated send-command paths.

## Risks

- Userspace ABI compatibility is central. Struct layout, compat pointer conversion, residual reporting, sense copying, and legacy return conventions must remain stable.
- `scsi_cmd_allowed()` is security-sensitive. Allowing a destructive opcode without `CAP_SYS_RAWIO` or write-open access would expose media modification or firmware-style operations.
- Transfer length validation differs between modern SG_IO and legacy ioctl paths; mistakes can cause oversized mappings or unexpected truncation.
- `sg_io()` frees the request after copying result data; any later access to `scmd` or `rq` would be invalid.
- Internal commands interpret some sense keys as non-errors for removable devices; changing that behavior can alter media-change handling.
- Deprecated ioctl warnings are intentionally noisy but still support old userspace.

## Test/Build Signals

- Build coverage should include native and `CONFIG_COMPAT` configurations.
- SG_IO tests should cover read, write, no-data, invalid interface id, invalid direction, timeout defaulting, sense-buffer copyout, and permission failures.
- Legacy ioctl tests should cover page-size limits, opcode-derived command length, special timeout cases, sense truncation to 16 bytes, and output copying.
- Security tests should verify that non-root read-only users can issue read-safe commands but cannot issue write/destructive commands without appropriate access.
- Error-recovery integration tests should verify `scsi_ioctl_block_when_processing_errors()` behavior for normal ioctls and nonblocking reset ioctls.
