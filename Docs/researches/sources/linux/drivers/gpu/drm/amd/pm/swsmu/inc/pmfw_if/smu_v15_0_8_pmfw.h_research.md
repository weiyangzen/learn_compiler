# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_8_pmfw.h

## Purpose
This header defines the PMFW-facing data contract for SMU 15.0.8 firmware. It captures firmware feature IDs, clock-level cardinalities, product FRU string lengths, PCIe/XGMI index enums, temperature and power sensor domains, and the packed metrics/static-metrics tables exchanged between the driver and PMFW.

## Important APIs/Data Structures
- Feature constants: `FEATURE_ID_*`, `NUM_FEATURES`, and `MGCG_*` IDs describe the firmware feature bitmap namespace.
- Clock/table sizing constants: `NUM_*_DPM_LEVELS`, `NUM_PCIE_BITRATES`, `NUM_XGMI_*`, and related array bounds.
- Index enums: `PCIE_LINK_SPEED_INDEX_TABLE_e`, `GFX_GUARDBAND_OFFSET_e`, `GFX_DVM_MARGIN_e`, `SYSTEM_TEMP_e`, `NODE_TEMP_e`, `SVI_TEMP_e`, and `SYSTEM_POWER_e`.
- Metrics payloads: `MetricsTable_t`, `SystemMetricsTable_t`, `VfMetricsTable_t`, `FRUProductInfo_t`, and `StaticMetricsTable_t`.
- `SMU_METRICS_TABLE_VERSION` identifies the expected metrics layout revision.

## Control Flow
The file has no executable control flow. Runtime flow is implicit: SMU code asks PMFW for metrics or static tables, the firmware fills these packed structures in shared memory, and the driver decodes fixed offsets and arrays according to this header.

## Dependencies
- Depends on fixed-width integer types being available through the including compilation unit.
- Uses GCC attributes for packed/aligned table layout.
- Its constants are intended to line up with SMU 15.0.8 PMFW and with the common SMU table-transfer paths.

## Integration Points
- Paired with `smu_v15_0_8_ppsmc.h` message IDs, especially metrics and static metrics retrieval.
- Consumed by SMU 15.0 board-specific code that sizes metrics buffers and interprets telemetry.
- Integrates with the common `smu_context` table path through firmware-owned shared memory rather than direct function calls.

## Risks
- Layout drift between PMFW and driver will silently corrupt telemetry interpretation because many structs are packed ABI payloads.
- Array bounds such as HBM, XCD, SVI, and system temperature counts are hardware-specific and must match firmware table producers.
- Feature IDs are numeric firmware ABI values; renumbering or inserting IDs would break feature masks.

## Test/Build Signals
- Header-only ABI file; build coverage comes from SMU 15.0 users including it and compiling table accesses.
- The packed/aligned attributes are important signals that normal C padding must not be introduced.
