# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/meter.c

## Purpose
Implements mlx5e TC flow meters backed by ASO flow-meter objects, including allocation, modification, sharing by police index, counters, and lifecycle management.

## Important APIs and Data Structures
Defines `struct mlx5e_flow_meter_aso_obj` for ASO object blocks with bitmap allocation and `struct mlx5e_flow_meters` for namespace, ASO SQ, locks, PD, hash table, and object lists. Exports meter modify/get/put/update/replace, namespace getter, flow meter manager init/cleanup, stats query, and base object ID access.

## Control Flow
Rate/burst conversion searches mantissa/exponent encodings for CIR and CBS, with PPS mode scaling. Meter modification posts an ASO WQE and polls completion. Allocation creates action/drop counters, then optionally allocates a slot from a partial ASO object or creates a new object. Replace finds or allocates by index, updates ASO parameters, and refcounts. Put decrements refs, removes hash entry, frees counters, and releases/destroys ASO slots and objects.

## Dependencies
Includes iopoll, math64, `lib/aso.h`, `en/tc/post_act.h`, `meter.h`, and `en/tc_priv.h`. Depends on mlx5 general object commands, ASO WQE helpers, flow counters, PD allocation, and QoS capabilities.

## Integration Points
Consumed by police action parsing and post-meter steering. `mlx5e_flow_meters_init` ties meters to a namespace and post-action instance during TC setup.

## Risks
ASO WQE serialization uses `aso_lock`, while meter object/hash lifecycle uses `sync_lock`; lock misuse can race updates and frees. Mantissa/exponent rounding can under-program requested rates. PPS scaling and large burst clamping must match hardware semantics.

## Test/Build Signals
Build requires ASO and flow meter general object support. Runtime signals include police rate/pps offloads, ASO modify completions, meter sharing by index, stats from act/drop counters, and cleanup with no ASO object leaks.
