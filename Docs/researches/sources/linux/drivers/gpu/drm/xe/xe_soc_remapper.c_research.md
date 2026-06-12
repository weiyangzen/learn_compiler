# Research: sources/linux/drivers/gpu/drm/xe/xe_soc_remapper.c

## Purpose
Initializes optional SoC remapper callbacks for telemetry and system-control region selection.

## Important APIs/Data Structures
- `xe_soc_remapper_init()` sets up the device lock and function pointers when corresponding device info flags are present.
- Internal helpers write `SG_REMAP_INDEX1` fields for telemetry and sysctrl regions under a spinlock.

## Control Flow
Initialization checks `xe->info.has_soc_remapper_telem` and `has_soc_remapper_sysctrl`. If either exists, it initializes `xe->soc_remapper.lock`; then it installs function pointers for the supported region types. Callback execution performs a locked MMIO read-modify-write to update the selected region index.

## Dependencies
Depends on SoC remapper register definitions, Xe device info/types, root tile MMIO access, and spinlock guard helpers.

## Integration Points
Other device code can call the installed `xe->soc_remapper.set_telem_region` or `set_sysctrl_region` callbacks without knowing register details.

## Risks
Callbacks are only installed when hardware support flags are set; callers must check for NULL callbacks. Region index validation is left to callers/hardware field width.

## Test/Build Signals
Build validates register definitions and device fields. Runtime validation is MMIO programming on platforms with telemetry or sysctrl remapper support.
