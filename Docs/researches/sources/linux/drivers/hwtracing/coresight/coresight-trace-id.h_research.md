# Research: sources/linux/drivers/hwtracing/coresight/coresight-trace-id.h

## Purpose
This header declares the CoreSight trace ID allocation API and defines the valid trace ID range shared by CPU trace sources, system components, and perf tracing.

## Important APIs/Data Structures
Key constants are `CORESIGHT_TRACE_ID_RES_0`, `CORESIGHT_TRACE_ID_RES_TOP`, and `IS_VALID_CS_TRACE_ID(id)`, which reserve ID 0 and IDs from `0x70` upward. Public APIs cover CPU allocation/read/release, map-specific CPU allocation/read/release, system and static system ID allocation, system ID release, and perf session start/stop notifications.

## Control Flow
The header describes expected allocator behavior: CPU IDs are allocated on demand and associated with CPUs, system IDs are allocated without CPU association, static IDs request a specific value, and perf sessions keep allocated IDs stable until the final session stops. Implementations live in `coresight-trace-id.c`.

## Dependencies
The header depends on Linux bit operations and CoreSight trace ID map type definitions supplied by CoreSight headers. Consumers must include it when they allocate trace IDs or participate in perf session lifetime management.

## Integration Points
It is included by trace ID users such as TPDA, Trace NoC, and CPU trace source code. The perf start/stop API integrates with sink-specific maps so independent sinks can maintain separate CPU-to-ID assignments on large systems.

## Risks
Consumers must not assume ID 0 or IDs at/above `0x70` are usable. Map-specific APIs require a properly initialized `struct coresight_trace_id_map`; passing an uninitialized map would corrupt allocation state. Perf callers must pair start/stop notifications to preserve ID stability.

## Test/Build Signals
Build signals include consumers compiling against the exported prototypes. Runtime signals include valid nonzero IDs from allocation calls, no invalid free warnings, stable perf trace IDs throughout sessions, and correct `-EINVAL` or `-EBUSY` handling for static requests.
