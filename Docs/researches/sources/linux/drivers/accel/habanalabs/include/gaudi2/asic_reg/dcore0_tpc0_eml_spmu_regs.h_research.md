# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_spmu_regs.h

## Purpose
Defines the statistical/performance monitor unit for TPC0 EML. The register map includes programmable event counters, split cycle counters, event selectors, overflow/status state, global PMU control, and identification registers.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_EML_SPMU_*` namespace. The primary data structures are six programmable event counters, the split cycle counter pair, `PMEVTYPER*` selector registers, and the global enable or overflow state registers. The header exports 64 address macros over the range `0x1000`-`0x1FFC`; representative entries are `mmDCORE0_TPC0_EML_SPMU_PMEVCNTR0_EL0`, `mmDCORE0_TPC0_EML_SPMU_PMEVCNTR1_EL0`, `mmDCORE0_TPC0_EML_SPMU_PMEVCNTR2_EL0`, `mmDCORE0_TPC0_EML_SPMU_PMEVCNTR3_EL0`, `mmDCORE0_TPC0_EML_SPMU_PMEVCNTR4_EL0`, `mmDCORE0_TPC0_EML_SPMU_PMEVCNTR5_EL0`.

## Control Flow
A normal profiling flow is to choose event types, clear counters, enable counting, run a workload, then sample counters and overflow status for analysis.

## Dependencies
Depends on profiling code and on event-number semantics defined elsewhere. The header provides the hardware plumbing, not the event taxonomy.

## Integration Points
Integrates with performance analysis and possibly auto-tuning or debug tooling around TPC0 workloads.

## Risks
Counter programming is error-prone because selectors, enables, and overflow state are separate. Split low/high counters also require careful read ordering for coherent snapshots.

## Test/Build Signals
Build signal is basic inclusion. Runtime confidence comes from counters changing as expected for known workloads after representative PMU configuration.
