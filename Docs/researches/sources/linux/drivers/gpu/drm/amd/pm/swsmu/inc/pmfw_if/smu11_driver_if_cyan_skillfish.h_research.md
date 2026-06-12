# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu11_driver_if_cyan_skillfish.h

## Purpose

`smu11_driver_if_cyan_skillfish.h` defines the compact SMU11 driver interface used by Cyan Skillfish. Unlike the large discrete-GPU PP table headers, this file mainly exposes interface versioning, firmware table IDs, and CPU/GFX/SOC telemetry metric structures.

## Important APIs and Data Structures

- `MP1_DRIVER_IF_VERSION` records the interface version and must be updated if structures change.
- `TABLE_*` macros define firmware table IDs for BIOS interface, watermarks, PM status log, DPM clocks, momentary PM, SMU metrics, and table count. Several are retained for backward compatibility even when not used by the driver.
- `SmuMetricsTable_t` captures one metrics sample with CPU core frequency, power, temperature, C0 residency, L3 frequency and temperature, GFX clock and temperature, SOC/video/display/memory clocks, voltage/current/power rails, socket power, SOC/edge temperatures, throttler status, and spare space.
- `SmuMetrics_t` wraps current and average metric tables plus sample start/stop times and an accumulator/count field.

## Control Flow

There is no executable control flow in this header. The Cyan Skillfish backend uses the table IDs to request metrics from PMFW and interprets the returned memory as `SmuMetrics_t`. Consumers in common code then expose those readings through PM metrics, GPU metrics, sensors, or sysfs-style interfaces as implemented by the backend.

## Dependencies

The file depends only on fixed-width integer types. It has no packed pragma in the visible content, so ABI stability depends on the compiler/kernel type layout matching the firmware contract for the simple scalar structs.

## Integration Points

`amdgpu_smu.c` selects `cyan_skillfish_set_ppt_funcs()` for MP1 IP version `11.0.8`. The backend should use this file to size and parse the SMU metrics table and to map common table IDs from `amdgpu_smu.h` to Cyan Skillfish firmware table indices.

## Risks

Metric arrays have fixed CPU/L3 dimensions, so code assuming a different core or cache count would read invalid data. Temperature units differ by field comments from common millidegree interfaces: core/GFX values are centi-Celsius in this table, and the backend must convert as needed. Backward-compatible table IDs that are defined but unused can lead to accidental transfers if maps are copied from another ASIC.

## Test and Build Signals

Compile signals include Cyan Skillfish backend references resolving to these table and metrics definitions. Runtime signals include successful metrics table reads, sensible current and average CPU/GFX/SOC clocks and temperatures, correct socket power reporting, and no attempts to use unsupported PP table or DPM table layouts from larger SMU11 discrete GPU headers.
