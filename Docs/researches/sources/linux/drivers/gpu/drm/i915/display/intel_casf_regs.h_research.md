# Research: sources/linux/drivers/gpu/drm/i915/display/intel_casf_regs.h

## Purpose
`intel_casf_regs.h` defines the MMIO registers and bit fields used to control CASF sharpness and its LUT. It provides pipe-relative register macros for sharpness control, LUT index, and LUT data.

## Important APIs and Data Structures
- `SHARPNESS_CTL(pipe)` maps to per-pipe sharpness control registers.
- `FILTER_EN`, `FILTER_STRENGTH_MASK`, `FILTER_STRENGTH(x)`, `FILTER_SIZE_MASK`, `SHARPNESS_FILTER_SIZE_3X3`, `SHARPNESS_FILTER_SIZE_5X5`, and `SHARPNESS_FILTER_SIZE_7X7` define the sharpness enable, strength, and filter-size fields.
- `SHRPLUT_INDEX(pipe)` and `SHRPLUT_DATA(pipe)` define the LUT programming interface.
- `INDEX_AUTO_INCR`, `INDEX_VALUE_MASK`, and `INDEX_VALUE(x)` support indexed LUT writes.

## Control Flow
Implementation code writes `SHRPLUT_INDEX()` with auto-increment and start index zero, streams LUT entries through `SHRPLUT_DATA()`, and then writes `SHARPNESS_CTL()` with enable, strength, and selected filter size. Disable flows clear `SHARPNESS_CTL()`.

## Dependencies
The header depends on `intel_display_reg_defs.h` for `_MMIO_PIPE()`, `REG_BIT()`, `REG_GENMASK()`, and `REG_FIELD_PREP()`.

## Integration Points
These macros are consumed by `intel_casf.c` and any future CASF debug/readout code. They interface directly with the display engine register block and use pipe A/B register offsets to derive per-pipe addresses.

## Risks
Wrong field masks or register offsets would program unrelated hardware state. The header only defines A/B base offsets, so any future pipe coverage must match `_MMIO_PIPE()` behavior and platform register layout. Filter-size values are field-prepped constants, so callers must not treat them as raw enum values unless they match the field encoding.

## Test and Build Signals
Build coverage validates macro names and dependency availability. Runtime signals are CASF enable/readout correctness: LUT writes should auto-increment, `FILTER_EN` should read back after enable, and strength/window fields should round-trip through `intel_casf_sharpness_get_config()`.
