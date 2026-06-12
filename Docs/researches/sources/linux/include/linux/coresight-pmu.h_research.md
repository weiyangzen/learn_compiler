# Research: sources/linux/include/linux/coresight-pmu.h

## Purpose
Defines constants used by the CoreSight ETM perf PMU interface and AUX hardware ID encoding.

## Important APIs/Data Structures
`CORESIGHT_ETM_PMU_NAME` names the PMU as `cs_etm`. `CORESIGHT_LEGACY_CPU_TRACE_ID(cpu)` defines the historical CPU trace ID formula. Bit masks define fields in the AUX hardware ID value: trace ID, sink ID, minor version, and major version. Version constants currently define major version 0 and minor version 1.

## Control Flow
There is no runtime flow in the header. Perf/CoreSight code composes and decodes IDs using these masks and constants.

## Dependencies
The header depends on `linux/bits.h` for `GENMASK_ULL()`.

## Integration Points
CoreSight perf event code and userspace trace decoders rely on these names and bit layouts when identifying ETM PMU data and mapping trace IDs to sinks.

## Risks
Changing field masks or version constants can break perf AUX data consumers. Legacy trace ID generation must remain compatible with older trace decoding expectations.

## Test/Build Signals
Build CoreSight ETM PMU support. Runtime signals include perf sessions reporting the expected `cs_etm` PMU, valid AUX hardware IDs, and correct trace/sink ID decoding by userspace tools.
