# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_12_ppt.c

## Purpose
This file provides SMU13.0.12-specific support used by the larger SMU13.0.6-style server/accelerator path. It defines feature/message mappings, initializes extra board/system metrics tables, builds a driver PPTABLE from PMFW static metrics, exposes metrics and temperature conversions for multi-AID/XCD/HBM hardware, and registers RAS EEPROM SMU callbacks. Unlike the desktop PPT files, this file exports shared helpers and data objects rather than installing a complete `pptable_funcs` table itself.

## Important APIs/Data Structures
- Exported maps: `smu_v13_0_12_feature_mask_map` and `smu_v13_0_12_message_map`.
- Table lifecycle: `smu_v13_0_12_tables_init`, `smu_v13_0_12_tables_fini`, `smu_v13_0_12_get_max_metrics_size`, and `smu_v13_0_12_get_system_metrics_size`.
- Driver PPTABLE setup: `smu_v13_0_12_setup_driver_pptable` fills `struct PPTable_t` from `StaticMetricsTable_t` and records serial/UID, FRU info, voltage, PLDM, node power, fast PPT, and XGMI limits.
- Metrics access: `smu_v13_0_12_get_smu_metrics_data`, `smu_v13_0_12_get_system_power`, `smu_v13_0_12_get_npm_data`, `smu_v13_0_12_get_gpu_metrics`, and `smu_v13_0_12_get_xcp_metrics`.
- Temperature support: `smu_v13_0_12_temp_funcs`, `smu_v13_0_12_get_temp_metrics`, and sensor-type mapping helpers for node, VR, and system/baseboard sensors.
- RAS support: `smu_v13_0_12_eeprom_smu_funcs`, `smu_v13_0_12_ras_smu_drv`, and helpers for RAS table version, bad-page count, MCA address, IPID, timestamp, and erase.
- Local macros: HBM stack iteration/validation, Q10 rounding via surrounding headers, and JPEG ring count conversion between firmware and GPU metrics layouts.

## Control Flow
Initialization creates a cached PMFW system metrics table and driver-side baseboard/GPU-board temperature metrics tables. Driver PPTABLE setup runs once when `pptable->Init` is false: it fetches static metrics, queries the metrics version, rounds Q10 static values into driver PPTABLE fields, records public serials as SOC/AID/XCD UIDs, copies FRU strings, conditionally records board voltage, PLDM version, NPM/fast-PPT limits, initializes XGMI max speed/width, and marks the table initialized.

Metrics reads assume the caller has updated the SMU metrics table through the surrounding 13.0.6 path. Generic metric members are translated from `MetricsTable_t`, usually by reporting the first instance for multi-instance clocks. System metrics are fetched through `SMU_MSG_GetSystemMetricsTable`, copied from the shared driver table into a cache, and reused until cache expiry.

Temperature metrics select baseboard or GPU-board output based on capability and topology, then pack sensor labels into the upper byte of each temperature entry. GPU and XCP metrics iterate VCN/JPEG/GFX instances, AID/XCD masks, XGMI links, HBM stack masks, and optional capability-gated fields such as host-limit and detailed temperature metrics.

RAS EEPROM operations send narrow SMC messages, including polling `GetBadPageCount` until EEPROM readiness or timeout. Multiword IPID and MCA address reads use message parameters to fetch low and high words separately.

## Dependencies
- SMU13.0.12 PMFW and PPSMC definitions: `smu_v13_0_12_pmfw.h`, `smu_v13_0_12_ppsmc.h`.
- Shared 13.0.6 path: `smu_v13_0_6_ppt.h` supplies metrics/static-table fetches, capability checks, partition metric structures, and GPU metric containers used here.
- AMDGPU subsystems: XGMI, FRU EEPROM, RAS, UMC active masks, XCP partitioning, UID registration, VCN instance topology, and PCIe/XGMI link helpers.
- SMU common table cache/driver table helpers and SMC message wrappers.

## Integration Points
- The exported maps are consumed by the parent 13.0.6/13.0.12 PPT registration path.
- `smu_v13_0_12_temp_funcs` plugs into SMU temperature metric dispatch.
- `smu_v13_0_12_ras_smu_drv` plugs into RAS EEPROM infrastructure and advertises capability flags based on SMU caps.
- Static metrics populate AMDGPU UID/FRU state and XGMI max speed/width visible to other subsystems.
- NPM/system power access supports hwmon or sysfs sensors for node/global power telemetry.

## Risks
- Capability checks are essential; many metrics fields are only valid when PMFW advertises the corresponding `SMU_CAP`.
- System metrics caching can return stale data until cache expiry, which is intentional but important for fast-changing telemetry.
- HBM stack temperature extraction depends on `adev->umc.active_mask`; invalid masks are warned and can suppress detailed stack output.
- Multi-instance indexing relies on `GET_INST`, AID/XCD masks, and XCP instance masks matching PMFW array layout.
- RAS bad-page count polling blocks in 10 ms steps until timeout when EEPROM is busy.
- This file does not own complete PPT registration; using it without the parent 13.0.6 integration leaves helpers unreachable.

## Test/Build Signals
- Build signal: PMFW structure fields, `SMU_CAP` constants, RAS SMU callbacks, XCP structures, and GPU metrics layouts must match surrounding headers.
- Initialization signal: system metrics cache and both temperature driver tables initialize; static metrics fetch fills the driver PPTABLE once and records UIDs/FRU info.
- Runtime signals: GPU metrics include XGMI, PCIe, HBM/AID/XCD, JPEG/VCN, throttling residency, and host-limit fields when capabilities permit.
- Sensor signals: baseboard metrics are only supported on physical node 0 in multi-node systems with temp metrics capability; GPU-board metrics require temp metrics capability.
- RAS signals: RAS EEPROM feature flag appears only when `SMU_CAP(RAS_EEPROM)` is supported, and bad-page table queries return valid counts or timeout errors.
