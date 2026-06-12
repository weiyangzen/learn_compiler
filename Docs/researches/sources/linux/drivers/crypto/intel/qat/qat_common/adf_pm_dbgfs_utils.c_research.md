# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs_utils.c

## Purpose
Provides formatting helpers that print PM register tables with upper- or lower-case keys extracted from firmware/admin PM info structures.

## Important APIs/Data Structures
`adf_pm_scnprint_table_upper_keys` and `adf_pm_scnprint_table_lower_keys`.

## Control Flow
Both wrappers call `pm_scnprint_table`, which walks a `pm_status_row` table, case-normalizes each key, extracts the masked field from a 32-bit PM info register array, and appends `key: value` lines into a caller buffer.

## Dependencies
Uses string case helpers, bitfield extraction, and the row-format definitions from `adf_pm_dbgfs_utils.h`.

## Integration Points
Intended for hardware-specific PM debugfs printers that want consistent table formatting without duplicating buffer logic.

## Risks
The temporary `key` buffer must be large enough for every table row. Formatting is otherwise straightforward but assumes register arrays and row offsets remain aligned with admin PM info layouts.

## Test/Build Signals
Meaningful PM debugfs table output is the main runtime signal.
