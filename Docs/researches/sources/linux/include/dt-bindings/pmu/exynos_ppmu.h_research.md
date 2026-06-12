# Research: sources/linux/include/dt-bindings/pmu/exynos_ppmu.h

## Purpose
This header defines PMU/performance-monitor binding constants: event or counter selectors shared by DTS and drivers for `exynos_ppmu`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_PMU_EXYNOS_PPMU_H`.
- Includes: none.
- Public macro surface: 12 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `PPMU` (12).
- Value shape: direct numeric assignments span `0` through `34`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `PPMU_RO_BUSY_CYCLE_CNT`, `PPMU_WO_BUSY_CYCLE_CNT`, `PPMU_RW_BUSY_CYCLE_CNT`, `PPMU_RO_REQUEST_CNT`, `PPMU_WO_REQUEST_CNT`, `PPMU_RO_DATA_CNT`, `PPMU_WO_DATA_CNT`, `PPMU_RO_LATENCY`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 12 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
PMU or PPMU-related DTS nodes and drivers use these constants to keep event/counter selections stable across source files. Provider tables must use the same numbering.

## Risks
The macro values are ABI between DTS files and drivers. Value or name changes can break existing users without compile-time diagnostics. Duplicate direct numeric values appear in 2 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `PPMU_RO_BUSY_CYCLE_CNT`, `PPMU_WO_BUSY_CYCLE_CNT`, `PPMU_RW_BUSY_CYCLE_CNT`. Run schema checks for DTS users and confirm provider tables accept the referenced values. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
