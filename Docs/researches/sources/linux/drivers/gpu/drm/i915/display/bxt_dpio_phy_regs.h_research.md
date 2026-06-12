# Research: sources/linux/drivers/gpu/drm/i915/display/bxt_dpio_phy_regs.h

## Purpose
- Defines Broxton DPIO PHY register offsets and bitfields for i915 display PHY programming.
- Covers PHY base addressing, PLL, common lane, reference, PCS, and TX lane/group registers.

## Important APIs/Data Structures
- Address helpers include `BXT_PHY_BASE()`, `_BXT_PHY()`, `_BXT_PHY_CH()`, `_MMIO_BXT_PHY_CH()`, `_BXT_LANE_OFFSET()`, and `_MMIO_BXT_PHY_CH_LN()`.
- PLL definitions include port PLL enable/lock/power fields, P1/P2 divisors, recalibration, M/N/M2 fields, gain/coefficients, lock threshold, and DCO amplitude fields.
- Common/reference/PCS/TX definitions cover power-good, IREF/GRC calibration, lane staggering, swing calculation, margin/transition scaling, de-emphasis, DCC delay ranges, and latency optimization.
- Uses i915 register wrapper macros like `_MMIO`, `_MMIO_PORT`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`.

## Control Flow
- This header has no executable flow. Display PHY code includes it to construct MMIO register identifiers and field values during PHY and PLL bring-up.

## Dependencies
- Depends on `intel_display_reg_defs.h` for register and bitfield construction macros.
- Encodes Broxton-specific address ranges for PHY0/PHY1/PHY2 and their channel/lane layouts.

## Integration Points
- Used by i915 display DPIO/PHY and DPLL management code outside this work item.
- The Makefile builds the broader display PHY code that consumes these definitions as part of i915.

## Risks
- PHY addressing is nonuniform across ports/channels; helper macros must choose the right base for each PHY/channel/lane combination.
- Register definitions are hardware ABI values and will compile even if a field is wrong.
- Some comments note spec assumptions, such as CL2CM availability for PHY1, which should be treated carefully in hardware enablement.

## Test/Build Signals
- Header-test coverage under i915 WERROR can validate include self-sufficiency.
- Runtime validation requires Broxton display link bring-up, PLL lock, calibration completion, and signal-quality testing for DP/HDMI paths.
