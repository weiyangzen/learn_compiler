# Research: sources/linux/drivers/scsi/scsi_priv.h

## Purpose

`scsi_priv.h` is the internal declaration hub for the SCSI mid-layer. It collects private status definitions, helper macros, and cross-file prototypes used by SCSI hosts, scanning, error handling, procfs, sysctl, sysfs, PM, netlink, device handlers, and block queues.

## Important APIs/data structures

- `enum scsi_ml_status`: internal SCSI mid-layer status byte values such as reservation conflict, no space, medium error, target failure, and command duration limit timeout.
- `scsi_ml_byte(int result)`: extracts the mid-layer status byte from a command result.
- `SCSI_EH_ABORT_SCHEDULED`: internal error-handler flag.
- `SCSI_SENSE_VALID(scmd)`: tests fixed-format sense buffer validity.
- Declarations for functions implemented in listed files: procfs helpers, scan helpers, sysctl init/exit, sysfs registration/device initialization/removal, netlink init/exit, and PM helpers.
- Config-dependent stubs for optional features: `CONFIG_SCSI_PROC_FS`, `CONFIG_SYSCTL`, `CONFIG_SCSI_NETLINK`, `CONFIG_PM`, and `CONFIG_SCSI_DH`.

## Control flow

The header has no runtime flow of its own. Its main control effect is compile-time selection: when a feature is disabled, callers receive inline no-op or success-returning stubs, allowing common SCSI initialization and teardown code to call optional subsystems unconditionally.

## Dependencies

It includes core Linux device support, SCSI device declarations, and sbitmap support. Many struct types are forward-declared to avoid unnecessary full includes. It assumes external definitions from the SCSI core and block layer for request queues, hosts, commands, and transport templates.

## Integration points

Listed implementation files use this header to share private SCSI mid-layer contracts. `scsi_netlink.c`, `scsi_pm.c`, `scsi_proc.c`, `scsi_scan.c`, `scsi_sysctl.c`, and `scsi_sysfs.c` all either include it or are declared by it. It is the bridge that lets subsystem init code depend on a stable internal API instead of individual source files.

## Risks

Because this file exposes private interfaces across many SCSI units, changes can create broad build breakage. Stub behavior must match the real function contract closely enough that disabled configurations do not diverge semantically. Internal result/status definitions must not leak to low-level drivers, as noted by the file comments.

## Test/build signals

The primary signal is matrix build coverage across optional configs: procfs, sysctl, netlink, PM, logging, and device handlers. A useful compile check is that callers build both when functions are real and when the inline stubs are selected.
