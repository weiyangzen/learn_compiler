# Research: sources/linux/drivers/hwtracing/coresight/coresight-ctcu.h

## Purpose
This header defines the CTCU driver's platform configuration and driver-private state for programming ETR trace-ID filter registers.

## Important APIs and Data Structures
- `ETR_MAX_NUM` limits one CTCU instance to two supported ETR devices.
- `struct ctcu_etr_config` describes an ETR ATID0 register offset and CTCU port number.
- `struct ctcu_config` groups per-SoC ETR configuration entries.
- `struct ctcu_drvdata` stores MMIO base, APB clock, device/CoreSight handles, spinlock, ATID offsets, and per-port trace ID refcounts.

## Control Flow
The header has no runtime flow. Probe code fills `ctcu_drvdata::atid_offset` from `ctcu_config`, and enable/disable paths mutate `traceid_refcnt` under the spinlock while programming ATID registers.

## Dependencies
It includes `coresight-trace-id.h` for `CORESIGHT_TRACE_ID_RES_TOP`, which sizes the trace ID refcount array. It relies on CoreSight and clock/device types being visible in compilation units.

## Integration Points
`coresight-ctcu-core.c` uses these structures for SoC match data and runtime state. The trace ID array aligns the CTCU helper with CoreSight trace ID allocation used by ETM/perf/sysfs paths.

## Risks
The fixed `ETR_MAX_NUM` constrains future SoCs with more ETR ports unless expanded. `port_num` is present in match data but current probe indexes offsets by array position, so match data ordering must align with port numbering. Refcount storage uses `u8`, with the same saturation risk as the implementation file.

## Test and Build Signals
Successful compile validates the trace ID array sizing against the trace ID subsystem. Runtime checks include match-data parsing, nonzero ATID offsets for connected ports, and stable refcounts across repeated enable/disable cycles.
