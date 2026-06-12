# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hti_regs.h

## Purpose
Defines the HDPORT/HTI register and bitfields used to discover firmware-reserved display resources.

## Important APIs and Data Structures
Defines `HDPORT_STATE`, `HDPORT_DPLL_USED_MASK`, `HDPORT_DDI_USED(phy)`, and `HDPORT_ENABLED`.

## Control Flow
The macros are read-only decode helpers for `intel_hti.c`: first check `HDPORT_ENABLED`, then use DDI and DPLL fields.

## Dependencies
Depends on `intel_display_reg_defs.h` for `_MMIO`, `REG_GENMASK`, and `REG_BIT` helpers.

## Integration Points
Feeds HTI initialization and reservation queries.

## Risks
`HDPORT_DDI_USED(phy)` computes bit positions from `phy`, so PHY enum numbering must align with hardware encoding. DPLL mask extraction must align with platform DPLL IDs.

## Test and Build Signals
Build checks validate macro availability; runtime register dumps on HTI-capable machines validate bitfield interpretation.
