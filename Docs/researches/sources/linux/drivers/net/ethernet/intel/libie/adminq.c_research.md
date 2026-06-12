# Research: sources/linux/drivers/net/ethernet/intel/libie/adminq.c

## Purpose
`libie/adminq.c` provides a small admin queue helper that converts firmware/admin queue return codes into stable string names for diagnostics.

## Important APIs/Data Structures
- Exported API: `libie_aq_str(enum libie_aq_err err)`.
- Static lookup table: `libie_aq_str_arr[]`, populated with `LIBIE_AQ_RC_*` names and a final unknown entry.
- Macro helper `LIBIE_AQ_STR(x)` maps enum values to strings.
- `__LIBIE_AQ_STR_NUM` points at the fallback unknown string index.

## Control Flow
`libie_aq_str()` validates the enum index against the array and checks for sparse/unset entries. Out-of-range or unset values are remapped to the unknown entry before returning the string pointer.

## Dependencies
- Includes `<linux/net/intel/libie/adminq.h>` for `enum libie_aq_err`.
- Uses Linux module/export infrastructure and exports in namespace `LIBIE_ADMINQ`.

## Integration Points
- Drivers and libie components can use `libie_aq_str()` when logging admin queue command failures.
- Firmware logging selects adminq support and uses admin queue command structures, though this file only provides stringification.

## Risks
- The string table must track enum values; missing entries fall back to unknown rather than crashing.
- The fallback index assumes the final array entry is the unknown string.

## Test/Build Signals
- Compile verifies enum names and namespace export.
- Runtime signal is meaningful diagnostic output for known admin queue return codes and safe fallback for unknown codes.
