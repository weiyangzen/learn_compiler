# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_12_pmfw.h

## Purpose
- Defines SMU 13.0.12 PMFW metrics and static data tables for a server/datacenter-style firmware interface.
- Provides feature, PCIe link, guardband, DVM margin, temperature, power, FRU, system metrics, VF metrics, and static metrics layouts.

## Important APIs/Data Structures
- `FEATURE_LIST_e` enumerates firmware features such as DPM, throttlers, ECC, APCC, telemetry, and other platform services.
- `MetricsTable_t` is the main packed/aligned runtime telemetry table with clocks, temperatures, power, energy, throttling, PCIe, xGMI, ECC/RAS, and partition-related fields.
- `SystemMetricsTable_t`, `VfMetricsTable_t`, and `StaticMetricsTable_t` expose system-level, virtualization, and mostly immutable platform data.
- `FRUProductInfo_t` carries product identity fields for field-replaceable-unit reporting.
- Temperature and power enums define indices into table arrays.

## Control Flow
- Firmware updates metrics tables; the driver reads them via the relevant SMU table-transfer path.
- Static metrics and FRU data are read less frequently to identify platform capabilities and board/product details.
- VF metrics provide a virtualization-facing subset for guests or VF-aware management code.

## Dependencies
- Uses `__attribute__((packed, aligned(4)))` and `#pragma pack(push, 4)` to pin binary layout.
- Depends on firmware and driver agreeing on enum indices used for array fields.
- Pairs with `smu_v13_0_12_ppsmc.h` for command transfer IDs.

## Integration Points
- Integrated by SMU 13.0.12 telemetry, RAS, virtualization, and management code.
- PCIe, xGMI, ECC, FRU, and partition fields connect PMFW telemetry to higher-level monitoring and error reporting.
- System and VF metric tables are integration points for host and virtualized consumers.

## Risks
- Mixed packing directives make layout compatibility sensitive to compiler and field changes.
- Metrics tables contain many arrays indexed by local enums; enum drift breaks interpretation without changing field names.
- Telemetry counters can wrap or use firmware-specific units, so consumers must not infer generic kernel units without conversion.

## Test/Build Signals
- Build success checks availability of metric table types to SMU 13.0.12 code.
- Runtime checks should validate table transfer, metrics version/size assumptions, plausible temperatures/power/clocks, FRU strings, and VF metric reads.
- RAS-oriented tests should confirm ECC/error fields update as expected under injected or reported events.
