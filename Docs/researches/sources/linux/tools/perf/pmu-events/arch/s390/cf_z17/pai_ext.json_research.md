# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_z17/pai_ext.json

## Purpose
This file defines z17 PAI extension events for NNPA-related activity. It exposes neural-network processing assist operations and related conditions to perf through the `PAI-EXT` unit.

## Important APIs/Data Structures
The file is an array of 37 event objects. Each object has `Unit`, `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`. `Unit` is always `PAI-EXT`. Event code `6144` is the aggregate `NNPA_ALL`; the remaining entries cover operations such as add, subtract, multiply, divide, min/max, activation functions, pooling, convolution, matrix multiply variants, tensor/frame categories, access exceptions, transforms, normalization, square root, inverse square root, and reduce.

## Control Flow
Perf treats this as static PMU event data. The build-time event generator converts the JSON into lookup tables. At runtime, selecting an alias programs the corresponding `PAI-EXT` event code. The aggregate event provides broad coverage, while operation-specific events allow more focused measurement.

## Dependencies
The file depends on z17 hardware support for the PAI extension PMU and its NNPA event codes. It also depends on perf's PMU event schema and generated-table build path. The event meanings are tied to the hardware NNPA definitions rather than code in this repository.

## Integration Points
The file integrates with z17 perf event discovery and runtime selection. It complements the z17 extended CPU-M-CF events that include some NNPA-related CPU counters, but this file is scoped to PAI-EXT operation counts rather than CPU-M-CF cycle or diagnostic counters.

## Risks
The main risk is conflating `NNPA_ALL` with the exact sum of every named event; the description says it sums nonzero NNPA counters, which is a hardware-defined aggregate. The `NNPA_IBM_RESERVED_9` entry should be handled carefully because it names a reserved slot. Similar matrix and tensor names can be easy to transpose during maintenance.

## Test/Build Signals
Validation should confirm parseable JSON, 37 entries, all required fields, unique event names, and `Unit=PAI-EXT` throughout. A perf build should show the aliases in generated event tables, and runtime availability depends on PAI-EXT support on the target s390 machine.
