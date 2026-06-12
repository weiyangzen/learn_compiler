# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power9/memory.json

## Purpose

This file defines 25 POWER9 PMU events grouped under memory. It includes memory and cache reload sources, load completion, LSU rejection and queue behavior, marked run/store events, instruction fetch from remote memory, nest reference clock, PMC overflow and rewind events, and a small number of floating-point or pump-prediction counters.

## Important APIs/Data Structures

The file is a top-level JSON array of event descriptors. Each descriptor has `EventCode`, `EventName`, and `BriefDescription`.

Important event families include `PM_DATA_FROM_*` for demand-load reload sources, `PM_LSU_*` and `PM_LRQ_*` for LSU and load request queue conditions, `PM_LD_CMPL` for completed loads, `PM_MRK_*` for marked run/store state, and `PM_PMC*_OVERFLOW` or `PM_PMC*_REWIND` for counter-management signals.

The `PM_NEST_REF_CLK` event is notable because its description gives a scaling rule: multiply by 4 to obtain PB cycles.

## Control Flow

The JSON file has no executable control flow. Consumers parse the array, validate each descriptor, and register the event names for POWER9 perf use.

At runtime, a user selection or metric reference resolves an event name such as `PM_DATA_FROM_L3` or `PM_LSU_REJECT_ERAT_MISS` to its event code. Any arithmetic, aggregation, or scaling is performed by higher-level perf code or metric definitions, not by this file.

## Dependencies

The file depends on the POWER9 PMU event descriptor schema and on hardware support for the listed event codes. It also depends on POWER9 terminology for nest clocks, memory source locality, LSU queues, load completion, marked stores, and PMC overflow or rewind behavior.

Derived metrics elsewhere may depend on these names for memory locality, load miss, and LSU rejection calculations.

## Integration Points

The file integrates with perf's POWER9 event catalog and provides named counters for memory hierarchy analysis. It supports metrics and manual investigations that compare local L2/L3 service, distant L2/L3 service, remote memory, load completion, and LSU rejection causes.

The nest reference clock event is an integration point with nest or PowerBUS timing analysis, while `PM_DATA_CHIP_PUMP_CPRED` and `PM_INST_GRP_PUMP_CPRED` connect memory grouping to pump-scope prediction diagnostics.

## Risks

The memory category includes several non-memory-management counters such as PMC overflow, PMC rewind, floating-point completion, and run SPURR. Consumers should avoid deriving strict subsystem assumptions from the file name alone.

The `PM_NEST_REF_CLK` scaling rule is in prose, not a structured `ScaleUnit` field. Tooling that only reads structured units will not automatically apply the multiply-by-4 rule.

## Test/Build Signals

`jq` parsing succeeds for this source file, and the file contains 25 event records. The discovered schema keys are `BriefDescription`, `EventCode`, and `EventName`.

Recommended validation includes JSON syntax checks, event-name uniqueness, non-empty event codes, and POWER9 perf PMU event table generation. Metric validation should confirm that memory and LSU metric expressions resolve all referenced names.
