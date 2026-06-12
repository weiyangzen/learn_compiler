# Research: sources/linux/drivers/scsi/scsi_sysctl.c

## Purpose

`scsi_sysctl.c` registers the SCSI sysctl table. Its only tunable in this file is the runtime SCSI logging level exposed at `dev/scsi/logging_level`.

## Important APIs/data structures

- `scsi_table`: const sysctl table containing the `logging_level` entry.
- `scsi_table_header`: registration handle returned by `register_sysctl()`.
- `scsi_init_sysctl()`: registers the table.
- `scsi_exit_sysctl()`: unregisters the table.
- `scsi_logging_level`: storage for the sysctl value, declared in `scsi_logging.h`.

## Control flow

Initialization calls `register_sysctl("dev/scsi", scsi_table)` and returns `-ENOMEM` if registration fails. The sysctl handler is `proc_dointvec_minmax`, constrained by `SYSCTL_ZERO` and `SYSCTL_INT_MAX`. Exit unregisters the saved table header.

## Dependencies

The file depends on Linux sysctl support and the SCSI logging declaration. `scsi_priv.h` provides the public init/exit prototypes or stubs when `CONFIG_SYSCTL` is disabled.

## Integration points

This file is the user-facing control path for `scsi_logging.h` macros when `CONFIG_SCSI_LOGGING` is enabled. It allows administrators or tests to update `scsi_logging_level` without rebuilding the kernel.

## Risks

The sysctl table is small, but teardown assumes the header was registered before `scsi_exit_sysctl()` is called. Logging-level changes are global and can alter logging volume across all SCSI hosts. The integer is not further validated against the 30 bits currently consumed by logging categories, so high unused bits can be set without direct effect.

## Test/build signals

Build requires `CONFIG_SYSCTL` for the real implementation; otherwise `scsi_priv.h` supplies stubs. Runtime validation is the existence of `/proc/sys/dev/scsi/logging_level`, successful writes within the min/max range, and visible changes in conditional SCSI logging when logging support is compiled in.
