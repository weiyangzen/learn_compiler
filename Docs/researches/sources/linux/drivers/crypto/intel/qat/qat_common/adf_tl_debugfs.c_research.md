# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_tl_debugfs.c

## Purpose
Formats telemetry history into debugfs reports, manages telemetry enable/disable control, and lets users map live ring-pair slots to RP telemetry views.

## Important APIs/Data Structures
Public helpers are `adf_tl_dbgfs_add` and `adf_tl_dbgfs_rm`; internal debugfs files are `device_data`, `control`, and one `rp_<A..>` file per RP slot.

## Control Flow
Helper collectors pull u32/u64 samples from the telemetry history ring under lock. Calculation routines convert raw counts into min/max/avg/current statistics, nanoseconds, or Mbps. `device_data` prints sample count, device-level counters, then per-slice and per-command-queue counters according to firmware-reported slice counts. `control` starts, restarts, or stops telemetry with a requested history depth. RP data files optionally remap a hardware ring pair into a telemetry slot and print per-RP counters plus the inferred service type. Remove tears down the debugfs tree and halts telemetry if it is still running.

## Dependencies
Depends on the generic telemetry backend, debugfs/seq_file helpers, counter metadata in `adf_tl_debugfs.h`, and service-mapping macros from device hardware data.

## Integration Points
Attached during debugfs setup after telemetry init; it is the only user-facing telemetry presentation layer in this file set.

## Risks
The debugfs layer is read-heavy and allocation-heavy, so lock ordering and sample-count math must stay correct. Restarting telemetry to change RP slot selection also transiently drops sampling, which userspace needs to understand.

## Test/Build Signals
Readable device/RP telemetry output, correct unit conversions, and successful control writes are the main validation signals.
