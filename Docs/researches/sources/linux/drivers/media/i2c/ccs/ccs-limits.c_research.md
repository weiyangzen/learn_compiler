# Research: sources/linux/drivers/media/i2c/ccs/ccs-limits.c

## Purpose

`ccs-limits.c` defines the generated `ccs_limits[]` metadata table. The table maps each logical CCS capability/limit to a hardware register address, total byte span, flags, and a debug name. `ccs-core.c` uses this table to bulk-read sensor capabilities into a compact in-memory limits buffer.

## Important APIs/Data Structures

- Public data symbol: `const struct ccs_limit ccs_limits[]`.
- Each entry contains a `CCS_R_*` register macro from `ccs-regs.h`, a `size` in bytes, optional `CCS_L_FL_SAME_REG`, and a human-readable `name`.
- The table ends with a guardian `{ 0 }` entry.
- Multi-register indexed limits use base register macros such as `CCS_R_FRAME_FORMAT_DESCRIPTOR(0)`, `CCS_R_BINNING_SUB_TYPE(0)`, and lane bitrate tables.

## Control Flow

This file has no functions. Runtime flow happens in `ccs-core.c`: module init walks `ccs_limits[]` to build offsets, and `ccs_read_all_limits()` walks it again to read each register span from the sensor or static-data override path.

## Dependencies

- Includes `ccs-limits.h` for `struct ccs_limit` and limit flags.
- Includes `ccs-regs.h` for generated register address macros and bit-width encodings.
- The numeric order must match `CCS_L_*` IDs in `ccs-limits.h`, except entries flagged `CCS_L_FL_SAME_REG` participate in the same logical limit area.

## Integration Points

- `ccs_module_init()` validates the table and builds `ccs_limit_offsets[]`.
- `ccs_read_all_limits()` uses `reg`, `size`, and `flags` to populate `sensor->ccs_limits`.
- `ccs_get_limit()` and `ccs_replace_limit()` convert logical limit IDs into values using the offset table derived from `ccs_limits[]`.
- Quirk code uses `ccs_replace_limit()` to patch values originally backed by this table.

## Risks

- The file is generated and marked do-not-modify; manual edits can desynchronize register metadata from `ccs-limits.h` and `ccs-regs.h`.
- Incorrect `size` values can cause under-reading, over-reading, or wrong offset computation for all later limits.
- Incorrect `CCS_L_FL_SAME_REG` use can shift logical IDs and break every `CCS_LIM()` consumer.
- Names are only debug strings, but misleading names can slow diagnosis of hardware capability problems.

## Test/Build Signals

- Build signal is successful compilation with `ccs-limits.h` and `ccs-regs.h`.
- Module-load signal is that `ccs_module_init()` does not hit `WARN_ON()` for extra entries or wrong `CCS_L_LAST` count.
- Probe signal is successful `ccs_read_all_limits()` and sane debug output for capability registers.
