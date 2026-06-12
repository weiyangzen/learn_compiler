# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_hwmgr.h

## Purpose
This header defines the Vega20 hardware-manager private state model and most constants used by `vega20_hwmgr.c`, thermal helpers, powertune helpers, and PPT processing. It maps generic PowerPlay concepts to Vega20 SMU feature IDs, DPM tables, overdrive state, registry-style defaults, and SMU table caches.

## Important APIs/Data Structures
- The anonymous `GNLD_*` enum enumerates Vega20 SMU feature slots and is used as the index into `struct smu_features smu_features[GNLD_FEATURES_MAX]`.
- `struct smu_features` records whether a firmware feature is supported, enabled, allowed, and its SMU bit/bitmap.
- `struct vega20_single_dpm_table`, `struct vega20_dpm_state`, and `struct vega20_dpm_table` model clock DPM levels and min/max limits for gfx, memory, soc, display, video, fabric, and PCIe clocks.
- `struct vega20_smc_state_table` caches SMU tables such as `PPTable_t`, `Watermarks_t`, metrics, activity monitor coefficients, and `OverDriveTable_t`.
- `struct vega20_registry_data` holds driver policy switches and default knobs that gate features before SMU enablement.
- `struct vega20_od8_settings` and related OD8 enums bind OverDrive8 capabilities and per-setting ranges/current/default values.
- `struct vega20_hwmgr` is the aggregate backend object stored in `pp_hwmgr->backend`.

## Control Flow
This header has no runtime flow by itself. The initialization path in `vega20_hwmgr.c` allocates `struct vega20_hwmgr`, fills registry defaults, maps `GNLD_*` entries to SMU feature bits, initializes DPM tables from firmware, and updates the fields as callbacks run. Other source files read these fields to decide whether firmware fan control, power containment, PPT limiting, thermal features, or DPM features are available.

## Dependencies
The header depends on `hwmgr.h`, `smu11_driver_if.h`, and `ppatomfwctrl.h` for generic PowerPlay types, SMU table definitions, clock identifiers, metrics structures, and Atom firmware voltage/boot structures.

## Integration Points
Its main integration point is `pp_hwmgr->backend`, which consumers cast to `struct vega20_hwmgr`. It also defines constants used by sysfs clock reporting, OD edits, SMU feature programming, watermark state tracking, UMD pstate selection, thermal output modes, and default registry values.

## Risks
- `GNLD_*` indexes must remain aligned with SMU feature masks and any user-visible feature reporting.
- Duplicate-looking DPM table update macros also appear in `hardwaremanager.h`, so future edits can diverge.
- Many fields encode firmware units or policy bits without type separation, increasing the chance of MHz/kHz/voltage-scale mistakes.
- The large backend struct is shared broadly; unrelated changes can have wide behavioral effects.

## Test/Build Signals
Build signals include type compatibility with `vega20_hwmgr.c`, `vega20_powertune.c`, and `vega20_thermal.c`. Runtime signals include correct feature enumeration in ppfeature output, populated DPM tables, valid OD8 ranges, and stable sensor/clock callbacks after DPM initialization.
