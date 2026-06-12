# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/gaudi2_coresight.h

## Purpose
This auto-generated header enumerates Gaudi2 CoreSight-related debug endpoints. It provides a stable index space for tracing, funnels, bus monitors, and performance monitors across the Gaudi2 topology.

## Important APIs/Data Structures
- `enum gaudi2_debug_stm_regs_index` indexes software trace macrocell endpoints from TPCs, HMMUs, MME blocks, EDMAs, VDECs, PSOC, PDMA, CPU, PMMU, routers, HBM controllers, and NIC debug blocks.
- `enum gaudi2_debug_etf_regs_index` mirrors the topology for ETF trace sinks/buffers.
- `enum gaudi2_debug_funnel_regs_index` provides funnel indices for the same distributed debug fabric.
- `enum gaudi2_debug_bmon_regs_index` covers bus-monitor instances.
- `enum gaudi2_debug_spmu_regs_index` covers system PMU instances.
- Each enum defines `*_FIRST` and `*_LAST` sentinels, which are important for array sizing and iteration.

## Control Flow
The file is declarative. Consumer code typically uses these enums as array indices into parallel tables of MMIO base addresses, names, capabilities, or debugfs nodes. The repeated DCORE and NIC naming patterns imply loops over topology groups, with the enum value determining which hardware block is selected for trace or monitoring operations.

## Dependencies
This header is self-contained. It depends on external code to supply actual register bases, programming sequences, and any mapping from these indices to MMIO windows or debug objects.

## Integration Points
- CoreSight enable/disable code for trace collection.
- Debug tooling that exposes trace sources and sinks by index.
- Performance-monitor and bus-monitor orchestration that needs a compact identifier per hardware block.

## Risks
- The enums are long and topology-dense; mismatched companion arrays would silently route debug operations to the wrong block.
- Auto-generated ordering matters. Re-generation can change numeric values if the topology source changes.
- The header gives identifiers, not capabilities, so consumer code must know which indices support which debug actions.

## Test/Build Signals
Good signals include successful compilation of any CoreSight table initializers that size arrays from `*_LAST`, runtime enumeration of expected DCORE/NIC debug blocks, and smoke tests that enable tracing or PMU collection on representative endpoints without index mismatches.
