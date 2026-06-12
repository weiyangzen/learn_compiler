# Research: sources/linux/drivers/platform/x86/amd/pmf/spc.c

## Purpose
`spc.c` collects Smart PC Capability inputs for the PMF Trusted Application policy engine. It gathers power, battery, platform-profile, sensor, lid, and custom BIOS input data into the TA enact table.

## Important APIs/Data Structures
Important functions are `amd_pmf_populate_ta_inputs()`, `amd_pmf_dump_ta_inputs()`, `amd_pmf_get_smu_info()`, `amd_pmf_get_battery_info()`, `amd_pmf_get_slider_info()`, `amd_pmf_get_sensor_info()`, and custom BIOS input helpers. It uses `struct ta_pmf_enact_table`, `struct pmf_bios_input_entry`, PMF metrics tables, and custom BIOS input bitmaps.

## Control Flow
`amd_pmf_populate_ta_inputs()` sets lid state and power source, refreshes SMU metrics through the PMF transfer table, reads battery properties, maps the current platform profile to a TA slider state, queries AMD SFH sensors for ambient light/user presence/platform posture, and consumes pending custom BIOS input entries from the ring buffer. Previous BIOS input values are preserved and replayed until updated.

## Dependencies
The file depends on ACPI lid status, power supply class devices named `BATT` or `BAT0`, AMD SFH sensor data, PMF SMU command transport, platform profile state, circular-buffer helpers, and Smart PC TA structure definitions.

## Integration Points
Smart PC policy execution calls this file to populate TA inputs before enacting policies. `acpi.c` supplies custom BIOS input events through the ring buffer, and `core.c`/TEE code controls Smart PC enablement and work scheduling.

## Risks
Battery lookup iterates known names and returns the last read value, so unusual battery naming can fail input population. Missing SFH sensors are tolerated with debug logs. Custom BIOS input arrays are split in the TA layout, making index mapping sensitive. Ring-buffer overwrite can drop old BIOS input events.

## Test/Build Signals
Runtime tests should validate TA input population with and without battery/SFH devices, lid state mapping, platform-profile-to-slider mapping, metrics table variants by CPU ID, custom BIOS input preservation and consumption, and debug dumps under `CONFIG_AMD_PMF_DEBUG`.
