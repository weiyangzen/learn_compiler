# Research: sources/linux/drivers/pps/sysfs.c

## Purpose
This file defines the sysfs attributes attached to PPS source devices.

## Important APIs/Data Structures
It creates read-only attributes `assert`, `clear`, `mode`, `echo`, `name`, and `path`. `pps_groups[]` exports the attribute group used by the PPS class in `pps.c`.

## Control Flow
The assert and clear show functions return timestamp plus sequence only when the source supports the respective capture mode. `mode` prints the capability mask, `echo` reports whether an echo callback is present, and `name`/`path` print source metadata from `struct pps_source_info`.

## Dependencies
The file depends on the device model, PPS kernel types, and class group integration from `pps.c`.

## Integration Points
Every registered PPS source device gets these attributes through `pps_class.dev_groups`. Client drivers populate `struct pps_source_info`, and event paths update the timestamps and sequence counters shown here.

## Risks
The show functions use `sprintf()` instead of `sysfs_emit()`, matching older style but requiring output lengths to remain bounded. There is no locking while reading timestamp and sequence fields, so sysfs reads may observe a race with event updates, though values are small scalar fields and informational.

## Test/Build Signals
Runtime signals are files under `/sys/class/pps/ppsN/`. Assert and clear files should remain empty for unsupported capture modes and should show `<sec>.<nsec>#<sequence>` after events.
