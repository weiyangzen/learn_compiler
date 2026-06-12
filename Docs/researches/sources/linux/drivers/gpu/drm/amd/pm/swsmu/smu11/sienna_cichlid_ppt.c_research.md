# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c

## Purpose

This file provides the SMU11.0.7-family powerplay implementation for Sienna Cichlid and related ASICs: Sienna Cichlid, Navy Flounder, Dimgrey Cavefish, and Beige Goby. It adapts the common AMDGPU SWSMU interfaces to this generation's firmware messages, table layouts, metrics revisions, OverDrive model, SmartShift data, ECC table access, STB collection, GPO control, and reset support.

## Important APIs/Data Structures

- `sienna_cichlid_set_ppt_funcs()` is the exported installer. It assigns `sienna_cichlid_ppt_funcs`, mapping tables, per-ASIC SMU driver interface versions, and message control.
- `sienna_cichlid_ppt_funcs` is the platform vtable for SMU lifecycle, DPM, display, sensor, OverDrive, metrics, reset, ECC, STB, I2C, and config-table operations.
- `GET_PPTABLE_MEMBER()` hides the layout difference between normal `PPTable_t` and `PPTable_beige_goby_t`; `get_table_size()` mirrors that split for table allocation/copying.
- `sienna_cichlid_message_map`, clock/feature/table/power/workload maps, and `sienna_cichlid_throttler_map` translate common IDs to firmware ABI values.
- `SmuMetricsExternal_t` wraps multiple metrics layouts (`SmuMetrics`, `SmuMetrics_V2`, `SmuMetrics_V3`, `SmuMetrics_V4`) selected by ASIC and firmware version.
- `OverDriveTable_t`, `DpmActivityMonitorCoeffIntExternal_t`, `DriverSmuConfigExternal_t`, `EccInfoTable_t`, `Watermarks_t`, and `SwI2cRequest_t` are the main firmware table payloads.

## Control Flow

Initialization installs the vtable and mappings, then selects the interface version for MP1 IP 11.0.7, 11.0.11, 11.0.12, or 11.0.13. PPTABLE setup calls the common VBIOS parser, copies the firmware PPTABLE with the correct layout size, appends AtomBIOS I2C/controller fields, checks hardware-DC/BACO/fan-control capabilities, points `smu->od_settings` at VBIOS OD limits, and applies SKU-specific PPTABLE quirks for selected ASUS boards.

SMC table setup allocates VRAM-backed SMU tables including ECC and external metrics/config tables, creates CPU mirrors, allocates the DPM context, and initializes STB unless running as an SR-IOV VF. DPM setup populates clock tables for gfx, soc, uclk, fclk, dcef/display/pixel/phy, and dual VCN vclk/dclk instances while honoring VCN harvesting and fine-grained DPM descriptors.

Metrics flow chooses V1, V2, or V3 metrics fields based on ASIC and PMFW version, then normalizes clocks, temperatures, activity, throttling, power, fan speed, PCIe state, unique ID fields, and SmartShift share data. GPU metrics export uses `gpu_metrics_v1_3`. Sensor reads are thin wrappers around those metrics plus PPTABLE fan/thermal values.

OverDrive flow fetches boot OD settings, preserves user OD values across resume when needed, validates gfx/uclk min/max and VDDGFX offset edits against VBIOS limits, and commits changed OD tables through `SMU_TABLE_OVERDRIVE`. Reset flow adds mode1 support probing and mode2 reset messaging with explicit ACK polling and PCI config-space restoration.

## Dependencies

The file depends on AMDGPU core, AtomBIOS access, Linux PCI/I2C APIs, RAS types, SMU common helpers, SMU v11 common helpers, the Sienna Cichlid SMU11 driver interface, SMU11.0.7 PPTABLE/PPSMC headers, and MP/NBIO/THM register definitions. Firmware version thresholds are embedded for metrics layout, ECC support, GPO control, USB2 notification, unique ID, voltage offset support, and reset support.

## Integration Points

- SWSMU calls `sienna_cichlid_ppt_funcs` for lifecycle, sysfs, hwmon, display, suspend/resume, reset, and metrics paths.
- Display code supplies watermark ranges and display clock requirements; the file writes watermarks and display/UCLK constraints to PMFW.
- RAS can query ECC counters through `get_ecc_info` when PMFW supports `SMU_TABLE_ECCINFO`.
- Debug/diagnostic paths can collect STB data directly from MP1 registers when STB is enabled.
- The I2C core sees multiple SMU-backed adapters, with RAS and FRU EEPROM buses assigned from those adapters.
- Runtime power management uses BACO sequencing, and GPU reset paths can use mode1 or mode2 callbacks from this file.

## Risks

The largest risk is firmware ABI drift: table sizes, metrics layout versions, message IDs, and feature bits vary across four ASIC IDs and multiple PMFW thresholds. Beige Goby requires alternate PPTABLE offsets, so missed `GET_PPTABLE_MEMBER()` usage can read the wrong field. Board-specific PPTABLE quirks and BACO disable lists are brittle PCI-ID policy. Metrics code mixes fallback register reads with PMFW-reported PCIe fields depending on firmware version; wrong thresholds can report bad telemetry. Mode2 reset directly waits on SMU message ACK and reloads PCI state, so timeout handling and lock ordering are critical. OD resume handling must preserve user settings without replaying stale boot-only fields.

## Test/Build Signals

Build signals include successful compilation against `smu11_driver_if_sienna_cichlid.h`, SMU11.0.7 PPTABLE structures, RAS ECC types, and all `pptable_funcs` members. Runtime signals include interface-version match for MP1 11.0.7/11/12/13, valid PPTABLE copy size for Beige Goby and other ASICs, populated DPM tables including FCLK and dual VCN clocks, correct metrics output across firmware thresholds, successful ECC table reads on PMFW >= `0x003a4600`, functional SMU I2C adapters, successful STB size detection when enabled, and reset/BACO paths that complete without hangs.
