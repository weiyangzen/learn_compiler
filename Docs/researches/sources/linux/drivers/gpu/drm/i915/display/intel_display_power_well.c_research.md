# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_power_well.c

## Purpose

This file implements hardware operations for individual i915 display power wells. It provides common refcount wrappers, direct well lookup/introspection, Haswell-style request/status control, Gen9+ DC-state pseudo-well behavior, Valleyview/Cherryview PUNIT/DPIO controls, Type-C cold blocking, Xe_LPD+ AUX controls, and operation tables consumed by the topology map.

## Important APIs/Data Structures

- `struct i915_power_well_ops` is the local hardware operation vtable: `sync_hw`, `enable`, `disable`, and `is_enabled`, optionally with register addresses.
- `struct i915_power_well_regs` groups BIOS, driver, KVMR, and debug request/status registers for HSW/ICL-style wells.
- Generic exported helpers include `lookup_power_well()`, `intel_power_well_enable()`, `disable()`, `sync_hw()`, `get()`, `put()`, state queries, name/domain/refcount accessors, and `intel_display_power_well_is_enabled()`.
- Platform operation tables include `i9xx_always_on_power_well_ops`, `hsw_power_well_ops`, `gen9_dc_off_power_well_ops`, `bxt_dpio_cmn_power_well_ops`, `vlv_*`, `chv_*`, `icl_aux_power_well_ops`, `icl_ddi_power_well_ops`, `tgl_tc_cold_off_ops`, `xelpdp_aux_power_well_ops`, and `xe2lpd_pica_power_well_ops`.
- Cherryview lane/channel helpers `chv_phy_powergate_ch()` and `chv_phy_powergate_lanes()` expose PHY power gating controls to encoder code.

## Control Flow

The generic layer translates a runtime well to its static instance, uses operation callbacks to enable/disable hardware on 0-to-1 and 1-to-0 refcount transitions, and caches `hw_enabled` after sync or enable/disable. Direct lookup scans the display's allocated well array by explicit ID and warns if a platform map is missing a requested well.

Haswell-style wells set or clear driver request bits, wait for status, handle fuse readiness for Gen9+ power gates, transfer BIOS requests to driver ownership during sync, and manage pipe IRQ clock-gating side effects. AUX wells branch between combo PHY, Type-C PHY/TBT, and later Xe_LPD+ AUX channel registers. The DC-off pseudo well disables DC states on enable and re-enables the selected DC5/DC6/DC3CO target on disable. Older Valleyview/Cherryview paths use PUNIT power-gate registers, display IRQ/polling setup, DPIO common reset, and PHY lane override tracking.

## Dependencies

The file depends heavily on MMIO helpers (`intel_de_read/write/rmw`), register definitions, display runtime PM assertions, parent pcode access, DMC/DMC wakelock helpers, AUX and Type-C code, DPIO/DKL PHY helpers, IRQ helpers, hotplug/polling, PPS/PSR/VGA/CRT helpers, and Valleyview sideband/PUNIT accessors. It also uses kernel polling and DRM diagnostics.

## Integration Points

`intel_display_power_map.c` assigns these operation tables to platform descriptors. `intel_display_power.c` drives the generic get/put and DC-state policy paths. Encoder and PHY code use the Cherryview lane/channel exports. AUX and Type-C code depend on the AUX power-well behavior to select TBT vs legacy mode, assert Type-C references, and exit or block TC cold when required.

## Risks

Hardware sequencing is the main risk. Request/status waits have platform-specific timeouts and known exceptions, so a wrong callback or index can produce hangs, timeouts, or inaccessible registers. DC-state programming interacts with DMC firmware and wakelocks; enabling deep states while required wells are still active can lose register context. Valleyview/Cherryview PUNIT and DPIO flows require sideband locking and PLL-disabled assertions. `lookup_power_well()` returns the first well after warning to avoid fatal init failure, which can mask a topology bug and cause follow-on misbehavior.

## Test/Build Signals

Build signals include all operation tables matching declarations in `intel_display_power_well.h`. Runtime signals include no power-well enable/disable timeout logs, no fuse wait warnings, expected AUX power status changes, clean DC5/DC6/DC9 transitions, and runtime PM debug state verification matching hardware enabled state. Platform coverage should include HSW-style wells, Gen9 DC-off, VLV/CHV DPIO, Type-C/TBT AUX, Xe_LPD+ AUX, and Xe2 PICA where available.
