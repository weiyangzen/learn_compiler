# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu14_driver_if_v14_0.h

## Purpose
- Defines the SMU 14.0 discrete GPU driver/PMFW shared interface, including the PPTable ABI, feature bits, DPM level counts, table identifiers, workload masks, interrupt context IDs, and many firmware-visible data tables.
- Acts as the authoritative layout contract for SMU table transfers such as PPTABLE, watermarks, metrics, driver configuration, overdrive, I2C commands, ECC information, and custom SKU data.

## Important APIs/Data Structures
- `PPTABLE_VERSION`, `NUM_*_DPM_LEVELS`, `NUM_FEATURES`, and the `FEATURE_*_BIT` macros define versioning, array sizes, and the 64-bit feature-control namespace.
- `PPTable_t` aggregates `PFE_Settings_t`, `SkuTable_t`, `CustomSkuTable_t`, and `BoardTable_t`, making it the central power-play table exchanged with PMFW.
- `OverDriveTable_t`, `OverDriveLimits_t`, `DriverSmuConfigExternal_t`, `DriverInfoTable_t`, `SmuMetricsExternal_t`, `WatermarksExternal_t`, `AvfsDebugTableExternal_t`, and `DpmActivityMonitorCoeffIntExternal_t` are table payloads selected by the `TABLE_*` IDs.
- I2C, SVI, VR, thermal, fan, PCIe/link, AVFS, and board GPIO enums encode fixed firmware argument values rather than kernel-local abstractions.

## Control Flow
- This header has no executable control flow; it encodes the data and ID values used by driver code when sending SMC/PPSMC messages and transferring tables.
- Typical usage is: allocate or populate one of the external table structs in driver-visible memory, select a `TABLE_*` ID, then ask PMFW to transfer the table to or from SMU memory.
- Feature control flows through bitmasks built from `FEATURE_*_BIT` values and power-domain enums such as `FEATURE_PWR_DOMAIN_e`.
- Runtime telemetry flows in the reverse direction through `TABLE_SMU_METRICS`, where PMFW fills `SmuMetrics_t` and the driver interprets fields such as clock averages, throttling percentages, temperatures, and energy counters.

## Dependencies
- Assumes fixed-width integer types are available through including translation units.
- Depends on PMFW using the exact same struct packing, enum values, array sizes, unit conventions, and table IDs.
- The names imply integration with SMC/PPSMC message definitions in adjacent `*_ppsmc.h` files, although this header itself does not include them.

## Integration Points
- Integrated by SMU 14.0 swsmu platform code that uploads PPTable data, reads metrics, applies workload masks, configures overdrive, and handles firmware interrupt contexts.
- Shared with VBIOS/BIOS and tools through table IDs marked for BIOS, driver, tools, DAL, and SMU metrics consumers.
- The `IH_INTERRUPT_CONTEXT_ID_*` values are the firmware-to-driver interrupt ABI for events such as BACO, AC/DC changes, thermal throttling, fan abnormal/recovery, and dynamic tables.

## Risks
- Struct layout drift is high impact because PMFW consumes binary table offsets; even a padding or array-size mismatch can corrupt later fields.
- Feature and table IDs are positional ABIs. Reordering or reusing values can silently make the driver command the wrong firmware behavior.
- Many fields carry scaled units such as MHz, Q-format voltages, watts, amps, centigrade, and percentages; unit mistakes would pass compilation but misconfigure power management.
- `MmHubPadding` and spare fields are explicitly reserved for firmware/internal alignment and should not be repurposed casually.

## Test/Build Signals
- Build coverage is primarily compile-time inclusion by the relevant AMDGPU SMU 14.0 code.
- Runtime signals include successful PMFW driver interface version negotiation, table transfer status values (`TABLE_TRANSFER_OK`, failure masks), sane SMU metrics, and correct interrupt context dispatch.
- Regression checks should exercise PPTable upload, metrics reads, watermark transfers, overdrive validation failures, I2C command table transfer, and suspend/BACO paths that consume feature and D-state masks.
