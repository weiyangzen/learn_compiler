# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_qos.c

## Purpose
Implements hierarchical scheduler QoS setup for TC mqprio, TBF, and ETS offloads, plus shared base-time calculation for time-aware features and initialization of PSFP.

## Important APIs/Data Structures
Public APIs are `sparx5_new_base_time()`, `sparx5_get_hsch_max_group_rate()`, `sparx5_qos_init()`, `sparx5_tc_mqprio_add/del()`, `sparx5_tc_tbf_add/del()`, and `sparx5_tc_ets_add/del()`. Internal scheduler state uses static `layers[SPX5_HSCH_LAYER_CNT]`, each containing leak-group metadata from `struct sparx5_lg`. Shaping uses `struct sparx5_shaper`; ETS uses `struct sparx5_dwrr`.

## Control Flow
Initialization computes leak-group resolution and leak time from hardware clock settings, disables all leak groups, initializes DCB, and initializes PSFP. TBF add converts bytes-per-second into kbit/s, finds a leak group by rate, scales rate and burst into hardware units, writes shaper registers, and links the scheduler element into that leak group. TBF delete removes the element and disables shaping. ETS validates and converts Linux weights into hardware DWRR costs with reversed band ordering.

## Dependencies
Depends on `sparx5_main.h`, `sparx5_qos.h`, PTP time reads, DCB initialization, PSFP initialization, and HSCH register macros.

## Integration Points
`sparx5_tc.c` dispatches TC qdisc offloads here. `sparx5_psfp.c` uses `sparx5_new_base_time()` for stream gates. Port config and QoS classification are separate in `sparx5_port.c`.

## Risks
The static `layers` table is global, so multi-device assumptions should be reviewed. Linked-list manipulation for leak groups requires exact first/last/singular handling. TBF delete does not check the result of group lookup before using `group`.

## Test/Build Signals
Runtime signals include `tc qdisc add mqprio`, root and per-queue TBF shaping, ETS weight behavior, no HSCH leak-list corruption after add/delete, and PSFP initialization. Build checks require TC qdisc offload structs and HSCH macros.
