# Research: sources/linux/drivers/gpu/drm/radeon/rv6xx_dpm.h

## Purpose
This header defines the private RV6xx DPM state model consumed by `rv6xx_dpm.c`. It describes software power levels, the derived hardware stepping state, and per-device feature flags needed to program RV6xx dynamic power management.

## Important APIs/Data Structures
`struct rv6xx_sclk_stepping` represents one engine-clock stepping point with VCO frequency and post divider. `struct rv6xx_pm_hw_state` is the main staging structure for programmed SCLK, MCLK, VDDC, backbias, PCIe Gen2 flags, selected index aliases, and activity thresholds. `struct rv6xx_power_info` is attached to `rdev->pm.dpm.priv` and carries feature flags such as voltage control, SCLK/MCLK spread spectrum, dynamic PCIe Gen2, thermal protection, display gap, and graphics clock gating, plus PLL/divider and current restriction state. `struct rv6xx_pl` is a BIOS-derived power level, and `struct rv6xx_ps` groups low, medium, and high power levels. The header also defines default UVD VCLK/DCLK values.

## Control Flow
The header has no executable control flow. Its layout determines how `rv6xx_dpm.c` stages BIOS-derived state into hardware-programmable arrays and how the Radeon PM core stores RV6xx-specific power-state payloads through `radeon_ps->ps_priv`.

## Dependencies
It includes `r600_dpm.h` for constants such as `R600_PM_NUMBER_OF_ACTIVITY_LEVELS`, `R600_PM_NUMBER_OF_MCLKS`, and voltage-level counts. It relies on kernel integer and bool typedefs already available through the including Radeon headers.

## Integration Points
`rv6xx_power_info` integrates with `rdev->pm.dpm.priv`; `rv6xx_ps` integrates with each `struct radeon_ps` via `ps_priv`. The default UVD clock constants are used when parsed PowerPlay states are classified as UVD states but lack explicit video clocks.

## Risks
Array dimensions and index fields must remain synchronized with R600 DPM constants and register power-level numbering. The low/medium/high representation assumes exactly three user-visible performance levels, while the hardware arrays also contain context-switch or lowest entries. Any change to these structures affects parsing, stepping generation, and debug output.

## Test/Build Signals
Build signals are successful compilation of RV6xx DPM code and any file including this header. Runtime validation is indirect: parsed power states should print correct low/medium/high clocks, DPM should program expected indexes, and UVD states should receive the default VCLK/DCLK only when appropriate.
