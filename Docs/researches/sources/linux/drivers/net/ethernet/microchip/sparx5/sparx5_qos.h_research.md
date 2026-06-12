# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_qos.h

## Purpose
Defines constants, small structures, and prototypes for Sparx5 scheduler QoS and TC qdisc offload support.

## Important APIs/Data Structures
The header defines scheduler layer counts, scheduling element counts, `SPX5_HSCH_L0_GET_IDX()`, leak group count, scheduler modes, rate/burst limits, DWRR cost limit, `struct sparx5_shaper`, `struct sparx5_lg`, `struct sparx5_layer`, and `struct sparx5_dwrr`. It declares QoS init and TC mqprio/TBF/ETS helpers.

## Control Flow
No standalone control flow exists. The macro `SPX5_HSCH_L0_GET_IDX(port, queue)` determines queue-level scheduler element indexes used by TC TBF dispatch in `sparx5_tc.c`.

## Dependencies
Includes `linux/netdevice.h` and assumes Sparx5 core types such as `struct sparx5`, `struct sparx5_port`, `SPX5_PRIOS`, and TC qdisc parameter structures are visible through including translation units.

## Integration Points
Used by `sparx5_qos.c` for implementation and by `sparx5_tc.c` to route TC qdisc operations. It is also part of the PSFP base-time path because `sparx5_new_base_time()` is implemented in the QoS source file.

## Risks
Scheduler constants are hardware contracts. Incorrect layer counts, SE counts, or rate/burst limits would make TC offload validation accept impossible configurations or reject valid ones. The L0 index macro embeds the normal hierarchy layout.

## Test/Build Signals
Build failures expose prototype drift against `sparx5_qos.c` and TC structs. Runtime signals are indirect: qdisc offloads should map root shaping to layer 2 port SEs and queue shaping to layer 0 queue SEs.
