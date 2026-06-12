# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_6_pmfw.h

## Purpose
- Defines SMU 13.0.6 firmware feature lists, link/guardband enums, multiple metrics table versions, VF metrics, and static metrics.
- Provides a versioned telemetry ABI for firmware that evolved its metrics layout over time.

## Important APIs/Data Structures
- `FEATURE_LIST_e`, `PCIE_LINK_SPEED_INDEX_TABLE_e`, and `GFX_GUARDBAND_e` define feature and link/voltage-margin index namespaces.
- `MetricsTableV0_t`, `MetricsTableV1_t`, and `MetricsTableV2_t` are packed/aligned telemetry layouts with increasing fields for clocks, power, temperatures, PCIe/xGMI, throttling, ECC/RAS, and other platform data.
- `VfMetricsTable_t` exposes virtual-function telemetry.
- `StaticMetricsTable_t` carries static platform properties.

## Control Flow
- Firmware writes the appropriate metrics table version; driver code reads it through table-transfer commands and chooses the matching layout.
- VF and static metrics are separate transfer payloads for virtualization and capability discovery.
- The table version selected by firmware determines how later fields should be parsed.

## Dependencies
- Uses GCC-style `__attribute__((packed, aligned(4)))` for binary layout.
- Depends on PMFW and driver agreeing on which metrics version is active.
- Pairs with `smu_v13_0_6_ppsmc.h` for table transfer and management commands.

## Integration Points
- Used by SMU 13.0.6 telemetry, virtualization, and platform management code.
- PCIe and xGMI link enums connect firmware metrics to interconnect monitoring.
- ECC/RAS fields integrate with error reporting and service diagnostics.

## Risks
- Parsing a V2 table as V0/V1, or the reverse, will misinterpret offsets without compile errors.
- Packed/aligned layout must be preserved exactly.
- Counter units and wrap behavior are firmware-defined; consumers need version-aware conversion.

## Test/Build Signals
- Build success verifies type definitions for SMU 13.0.6 code.
- Runtime validation should read each supported metrics table, check version/size handling, and verify plausible values for clocks, power, temperatures, PCIe/xGMI, and VF metrics.
- RAS tests should validate ECC/error fields when firmware reports events.
