# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hti.c

## Purpose
Reads and interprets HDPORT/HTI firmware-reserved display resources before display outputs are created.

## Important APIs and Data Structures
Exports `intel_hti_init()`, `intel_hti_uses_phy()`, and `intel_hti_dpll_mask()`. The key state is `display->hti.state`, populated from the `HDPORT_STATE` register when `DISPLAY_INFO(display)->has_hti` is set.

## Control Flow
Initialization reads `HDPORT_STATE` once. Later queries check `HDPORT_ENABLED` before reporting whether a given PHY is reserved via `HDPORT_DDI_USED(phy)` or returning the DPLL bit mask from `HDPORT_DPLL_USED_MASK`.

## Dependencies
Uses DRM warnings, `intel_de_read()`, display info feature data, and register definitions from `intel_hti_regs.h`.

## Integration Points
Other display initialization paths can call these helpers to avoid using PHYs or DPLLs that HTI has reserved. The file only exposes query state and does not modify hardware.

## Risks
The comment in `intel_hti_dpll_mask()` notes that DPLL mask values must match platform definitions, making enum/bitfield drift a risk. Calling `intel_hti_uses_phy()` with `PHY_NONE` triggers a warning and returns false.

## Test and Build Signals
Signals are boot-time display initialization on HTI-capable platforms, unit-style checks of `HDPORT_STATE` decoding, and build coverage with `has_hti` true and false.
