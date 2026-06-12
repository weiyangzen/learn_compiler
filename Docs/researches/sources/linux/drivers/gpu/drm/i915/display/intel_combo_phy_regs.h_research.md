# Research: sources/linux/drivers/gpu/drm/i915/display/intel_combo_phy_regs.h

## Purpose
`intel_combo_phy_regs.h` defines MMIO base addresses, register access macros, and bitfields for Intel combo PHY common lane, compensation, PCS, TX, and DPHY check registers.

## Important APIs/Data Structures
- `_ICL_COMBOPHY()` maps `enum phy` to platform PHY base addresses for PHY A through E.
- CL register macros include `ICL_PORT_CL_DW5()`, `ICL_PORT_CL_DW10()`, `ICL_PORT_CL_DW12()`, power-down lane masks, and CL power-down fields.
- COMP register macros include `ICL_PORT_COMP_DW0()`, `DW1`, `DW3`, `DW8`, `DW9`, `DW10`, plus `COMP_INIT`, process, voltage, and `IREFGEN` fields.
- PCS register macros define AUX/group/lane address ranges and `DCC_MODE_SELECT_MASK`, `RUN_DCC_ONCE`, `COMMON_KEEPER_EN`, and latency fields.
- TX register macros define AUX/group/lane address ranges and swing, cursor, training, scaling, RCOMP, LDO, scalar, and ODCC clock fields.
- `ICL_DPHY_CHKN()` exposes the DPHY check register and AFE-over-PPI strap bit.

## Control Flow
- The header has no runtime flow; callers compose register addresses from PHY/lane/group selectors and use bit masks to read/write fields.
- Group versus lane-specific macros allow code to program all lanes or individual lanes depending on hardware requirement.

## Dependencies
- Includes `intel_display_reg_defs.h` for MMIO and bitfield helper macros.
- Assumes `enum phy` numeric ordering matches `_PICK()` base address selection.

## Integration Points
- Used by `intel_combo_phy.c` for common PHY init, verification, and lane power.
- Also likely used by DDI/DSI training code for TX swing, cursor, and lane-specific settings.

## Risks
- Base address mapping is a high-impact source of failure; a wrong PHY index would redirect every register access.
- Some fields are protocol- or platform-specific; using them outside intended display versions can cause ineffective or unsafe programming.
- Lane power masks are encoded as "power down" masks, which is easy to invert when adding new logic.

## Test/Build Signals
- Build coverage catches syntax and missing helper definitions only.
- Runtime validation should inspect register dumps after PHY init and lane-power changes on representative platforms.
