# Research: sources/linux/drivers/scsi/scsi_logging.h

## Purpose

`scsi_logging.h` defines the SCSI mid-layer logging control scheme. It gives the rest of the SCSI code a compile-time and runtime gated set of macros for emitting diagnostic messages by subsystem area, such as error recovery, timeouts, scan, queueing, completion, and ioctl handling.

## Important APIs/data structures

- `scsi_logging_level`: external global bitfield containing all logging levels.
- `SCSI_LOG_*_SHIFT` and `SCSI_LOG_*_BITS`: define ten 3-bit fields in `scsi_logging_level`.
- `SCSI_LOG_LEVEL(SHIFT, BITS)`: extracts one log-level field.
- `SCSI_CHECK_LOGGING(SHIFT, BITS, LEVEL, CMD)`: executes `CMD` only when the selected field is above `LEVEL`.
- Public logging macros include `SCSI_LOG_ERROR_RECOVERY`, `SCSI_LOG_TIMEOUT`, `SCSI_LOG_SCAN_BUS`, `SCSI_LOG_MLQUEUE`, `SCSI_LOG_MLCOMPLETE`, `SCSI_LOG_LLQUEUE`, `SCSI_LOG_LLCOMPLETE`, `SCSI_LOG_HLQUEUE`, `SCSI_LOG_HLCOMPLETE`, and `SCSI_LOG_IOCTL`.

## Control flow

When `CONFIG_SCSI_LOGGING` is enabled, each public macro expands into a field extraction from `scsi_logging_level`, an unlikely branch check, and execution of the caller-supplied logging statement. When the config option is disabled, all logging macros become no-ops and should compile out of callers.

## Dependencies

The header depends on `CONFIG_SCSI_LOGGING` and on an external definition of `scsi_logging_level`. It is used by listed files such as `scsi_proc.c`, `scsi_scan.c`, and `scsi_sysfs.c` for conditional scan and lifecycle diagnostics.

## Integration points

The runtime control exposed by `scsi_sysctl.c` maps to this header's `scsi_logging_level` variable. Scan code uses `SCSI_LOG_SCAN_BUS` around INQUIRY, REPORT LUNS, and target probing decisions.

## Risks

The macros accept arbitrary `CMD` blocks, so callers must avoid side effects that are required for correctness. The threshold test uses `>` rather than `>=`, which is intentional but easy to misread. The layout reserves only ten 3-bit fields, so adding categories requires careful bit allocation.

## Test/build signals

Build coverage should include both `CONFIG_SCSI_LOGGING=y` and disabled configurations. Runtime validation can be done indirectly by changing `/proc/sys/dev/scsi/logging_level` when sysctl support is enabled and verifying that SCSI scan logs appear only for the configured category levels.
