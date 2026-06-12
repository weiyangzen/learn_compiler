# Research: sources/linux/drivers/gpu/drm/i915/display/intel_combo_phy.c

## Purpose
`intel_combo_phy.c` initializes, verifies, powers lane subsets, and uninitializes Intel combo PHY hardware used by display ports on ICL-family and newer platforms. It programs process/voltage compensation reference values, PHY misc muxing, lane power masks, and master/slave compensation behavior.

## Important APIs/Data Structures
- Public APIs: `intel_combo_phy_init()`, `intel_combo_phy_uninit()`, and `intel_combo_phy_power_up_lanes()`.
- `for_each_combo_phy` and reverse variant iterate physical PHYs filtered by `intel_phy_is_combo()`.
- `struct icl_procmon` stores named process-monitor reference values for `DW1`, `DW9`, and `DW10`.
- `icl_procmon_values[]` maps voltage/process combinations to register payloads.
- Helpers include `icl_get_procmon_ref_values()`, `icl_set_procmon_ref_values()`, `check_phy_reg()`, `icl_verify_procmon_ref_values()`, `has_phy_misc()`, `icl_combo_phy_enabled()`, `ehl_vbt_ddi_d_present()`, `phy_is_master()`, and `icl_combo_phy_verify_state()`.

## Control Flow
- `intel_combo_phy_init()` calls `icl_combo_phys_init()`, which iterates combo PHYs, skips already verified ones, handles PHY_MISC power/mux setup where present, programs display version 12+ ODCC/DCC settings, writes procmon reference values, enables IREFGEN on master PHYs, sets `COMP_INIT`, and enables CL power-down.
- `intel_combo_phy_power_up_lanes()` computes a `PWR_DOWN_LN_MASK` value based on DSI/non-DSI, lane count, and lane reversal, then updates `ICL_PORT_CL_DW10()`.
- `intel_combo_phy_uninit()` calls `icl_combo_phys_uninit()` in reverse order, warns or debugs if PHY A state changed unexpectedly, powers PHY_MISC down where present, and clears `COMP_INIT`.
- Verification checks expected values before skipping initialization and before warning on uninit.

## Dependencies
- Uses register definitions from `intel_combo_phy_regs.h`, display MMIO helpers from `intel_de.h`, platform/display data from `intel_display_types.h`, BIOS presence helpers, and logging from DRM.
- Depends on `intel_phy_is_combo()`, `phy_name()`, display platform flags, and VBT child-device presence.

## Integration Points
- Called by display power/init sequencing before encoders use combo PHYs.
- Lane power API is used by port-specific enable paths to power down unused lanes for DP/HDMI/DSI configurations.
- BIOS/VBT interpretation influences EHL/JSL PHY A mux between DDI-D external display and internal DDI-A/DSI uses.

## Risks
- PHY register programming is platform-sensitive; `has_phy_misc()` and `phy_is_master()` must match hardware topology to avoid touching absent registers or missing required master compensation.
- Lane reversal handling differs for DSI and non-DSI; wrong masks can leave active lanes powered down.
- Uninit warns if firmware or other agents changed state; old IFWI on TGL/DG1 has a known exception.
- `MISSING_CASE()` fallthrough paths choose defaults but may hide unsupported lane count or process values.

## Test/Build Signals
- Build coverage catches register macro drift and missing platform helpers.
- Runtime signals are DRM KMS debug/warn logs for state mismatch, missing cases, and conflicting VBT DDI-D/internal display claims.
- Hardware validation should cover ICL/TGL/RKL/DG1/ADL-S/EHL/JSL topologies, DSI and non-DSI lane counts, and suspend/resume init/uninit cycles.
