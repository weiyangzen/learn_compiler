# Research: sources/linux/include/linux/resctrl_types.h

## Purpose
This header contains shared resctrl event IDs and memory-bandwidth-monitoring transaction bit definitions. It is a compact type/constant layer used by `resctrl.h` and architecture code.

## Important APIs/data structures
Macros define MBA and MBM constants such as `MAX_MBA_BW`, `MBM_OVERFLOW_INTERVAL`, individual transaction bits from `READS_TO_LOCAL_MEM` through `DIRTY_VICTIMS_TO_ALL_MEM`, `MAX_EVT_CONFIG_BITS`, and `NUM_MBM_TRANSACTIONS`. `enum resctrl_event_id` defines QoS L3 occupancy, MBM total/local events, Intel telemetry events, and `QOS_NUM_EVENTS`. Helper macros include `QOS_NUM_L3_MBM_EVENTS` and `MBM_STATE_IDX`.

## Control flow
There is no runtime control flow. Consumers use the enum values to select monitoring events, index MBM state arrays, and validate configurable transaction bit masks.

## Dependencies
The file expects `BIT()` and `GENMASK()` macros from normal Linux bitops context, though it does not include those headers directly.

## Integration points
It integrates resctrl core code, architecture monitoring backends, MBM configuration paths, and event configuration APIs. The event IDs mirror hardware-facing QoS event encodings for RDT-style systems.

## Risks
Event enum values are used as identifiers and array offsets, so reordering or changing them can break counter reads and state indexing. Transaction bit masks must stay consistent with hardware-supported MBM configuration.

## Test/build signals
Build resctrl users on architectures with monitoring support. Runtime signals include correct MBM event enablement, event configuration parsing, telemetry event exposure where supported, and valid indexing through `MBM_STATE_IDX`.
