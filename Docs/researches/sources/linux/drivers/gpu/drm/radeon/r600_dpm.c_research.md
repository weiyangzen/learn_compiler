# Research: sources/linux/drivers/gpu/drm/radeon/r600_dpm.c

## Purpose

`r600_dpm.c` provides shared R600-family dynamic power management helpers. It prints BIOS power-state metadata, computes display timing and transition thresholds, programs clock/voltage/power-level registers, enables thermal interrupt support, parses ATOM PowerPlay extension tables into Radeon DPM dynamic state, frees those allocations, and derives PCIe generation/lane support.

## Important APIs/Data Structures

- `r600_utc[]` and `r600_dtc[]` are default up/down threshold constants exported from `r600_dpm.h`.
- Display/timing helpers include `r600_dpm_get_vblank_time()`, `r600_dpm_get_vrefresh()`, `r600_calculate_u_and_p()`, and `r600_calculate_at()`.
- Register programming helpers cover graphics clock gating, global dynamic PM, thermal protection, ACPI static PM, dynamic PCIe Gen2, SCLK/MCLK control, SPLL bypass, BSP/AT/TC trend controls, voltage response timing, clock entries, GPIO voltage pins, and power-level profile fields.
- Power-state helpers include `r600_start_dpm()`, `r600_stop_dpm()`, `r600_power_level_get_current_index()`, `r600_power_level_get_target_index()`, and wait helpers for profile transitions.
- ATOM parsing uses local `union power_info` and `union fan_info` overlays, plus Radeon DPM tables stored under `rdev->pm.dpm.dyn_state`.
- `r600_parse_extended_power_table()` and `r600_free_extended_power_table()` allocate and release dependency tables for VDDC/VDDCI/MVDD, phase shedding, CAC leakage, VCE, UVD, SAMU, ACP, PPM, and PowerTune data.

## Control Flow

The early helper section prints classification/capability/status information and derives display timing from the first enabled CRTC with a valid hardware mode. Calculation helpers turn requested activity thresholds and clock ratios into hardware register fields.

Most middle-section functions are thin register writers. They set or clear one field at a time with `WREG32_P()`, write direct registers with `WREG32()`, and poll hardware state with `udelay()` loops bounded by `rdev->usec_timeout`. `r600_start_dpm()` disables SCLK/MCLK control, enables global DPM, waits for vblank on CRTCs 0 and 1, toggles SPLL bypass twice while waiting for change status, then reenables SCLK/MCLK control. `r600_stop_dpm()` clears global DPM enable.

Thermal setup checks whether the interrupt path is installed and whether the ASIC has an internal thermal sensor. `r600_dpm_late_enable()` programs a min/max range, enables `rdev->irq.dpm_thermal`, and calls `radeon_irq_set()`.

PowerPlay parsing begins by locating the ATOM `PowerPlayInfo` data table with `atom_parse_data_header()`. `r600_get_platform_caps()` extracts platform caps and response times. `r600_parse_extended_power_table()` conditionally walks table revisions and offsets: fan table, clock/voltage dependency tables, max DC limits, phase shedding, CAC/TDP fields, leakage tables, then extended-header tables for VCE, UVD, SAMU, PPM, ACP, and PowerTune. Each table allocation stores count and converted little-endian fields into Radeon runtime structures. On allocation failure, already allocated extended state is freed.

The PCIe helpers choose a supported generation from explicit ASIC values, system capability masks, and defaults; choose lane width from explicit ASIC lanes or defaults; and encode a lane count into hardware field values.

## Dependencies

The file includes `radeon.h`, `radeon_asic.h`, `r600d.h`, `r600_dpm.h`, and `atom.h`. It depends on DRM mode lists and `drm_mode_vrefresh()`, Radeon CRTC state, ATOM BIOS structures and `atom_parse_data_header()`, endian conversion helpers, Radeon DPM dynamic-state structures, register macros from `r600d.h`, allocation helpers such as `kzalloc_obj()` and `kzalloc_objs()`, and IRQ/thermal infrastructure.

## Integration Points

These helpers are called by chip-specific R600/R700 DPM implementations to program common hardware blocks and parse common BIOS tables. Parsed dependency tables populate `rdev->pm.dpm.dyn_state`, which later power-state selection and clock/voltage code consumes. Thermal setup integrates with Radeon IRQ handling. Display timing helpers integrate with KMS mode state to choose transition timing that avoids visible artifacts. PCIe helpers feed dynamic PCIe speed/lane programming in higher-level DPM code.

## Risks

The ATOM parsing path trusts BIOS offsets after table-size/version checks; incorrect offset arithmetic or missing bounds validation can misread firmware data. Allocation failure cleanup is manual and must stay synchronized with new dynamic tables. Register helpers use raw field programming, so wrong masks or power-level index mapping can program incorrect voltage or clock states. Poll loops do not return timeout status, which can hide hardware that failed to transition. Thermal range defaults are conservative but marked uncertain in the header, and changing them affects interrupt behavior.

## Test/Build Signals

Build signals include all ATOM structure definitions, DPM fields, and R600 register macros resolving. Runtime signals include successful PowerPlay table parsing during driver init, populated fan/dependency tables visible to DPM code, dynamic PM enabling/disabling without hangs, profile indices reaching requested levels, thermal IRQ setup succeeding only for supported internal sensors, and PCIe generation/lane choices matching platform capabilities. BIOS parsing failures should return `-EINVAL` or `-ENOMEM` without leaking previously allocated tables.
