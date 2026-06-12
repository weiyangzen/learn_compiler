# Research: sources/linux/drivers/devfreq/event/exynos-nocp.h

## Purpose
`exynos-nocp.h` is the register and bitfield contract for the Exynos NoC probe event driver. It does not implement runtime logic; it names the MMIO layout and masks used to configure measurement sources and alarm modes.

## Important APIs/data structures
- `enum nocp_reg`: register offsets for control, statistics, alarms, and four counters.
- Bit macros for:
  - `NOCP_MAIN_CTL_*`
  - `NOCP_CFG_CTL_*`
  - `NOCP_CNT_SRC_INTEVENT_*`
  - `NOCP_CNT_ALARM_MODE_*`
- These definitions are consumed directly by `exynos-nocp.c` through `regmap_read/write/update_bits()`.

## Control flow
- No executable control flow exists in this header.
- Its practical control flow is compile-time substitution: the driver uses these offsets/masks to sequence disable, source selection, alarm setup, and readback operations.

## Dependencies
- Standard kernel bit helpers such as `BIT()`.
- Tight coupling to Exynos NoC hardware register layout.

## Integration points
- Included by `exynos-nocp.c`.
- Defines the vocabulary that lets the provider translate devfreq-event operations into NoC register accesses.

## Risks
- Any mismatch between these constants and the real hardware revision would corrupt event configuration or data interpretation.
- The header bakes in a four-counter view; alternate hardware revisions with different widths or packing would need a driver change, not just DT changes.

## Test/build signals
- The primary signal is successful compilation of `exynos-nocp.c`.
- Runtime validation comes indirectly: if `set_event()` and `get_event()` in the provider behave correctly, these offsets and masks are consistent with the hardware.
