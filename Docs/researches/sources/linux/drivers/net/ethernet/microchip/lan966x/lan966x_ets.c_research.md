# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_ets.c

## Purpose
This file implements Enhanced Transmission Selection offload for LAN966x port schedulers, configuring DWRR weights for traffic classes.

## Important APIs/Data Structures
The exported functions are `lan966x_ets_add` and `lan966x_ets_del`. Inputs are `struct tc_ets_qopt_offload` and per-port scheduler element `SE_IDX_PORT + port->chip_port`. `lan966x_ets_hw_cost` converts software weights into hardware DWRR cost values.

## Control Flow
Add accepts only root ETS with exactly eight bands. It requires a fixed priority map where priorities map to descending queue indexes, rejects quanta with zero weight, finds the minimum active weight, writes cost values for active bands, and programs the DWRR count. Delete clears all per-priority DWRR costs and disables DWRR count.

## Dependencies
It depends on `lan966x_main.h` for TC types, queue constants, scheduler indexes, and QSYS register access.

## Integration Points
The broader LAN966x TC setup path calls these helpers for ETS qdisc offload. It shares scheduler state with CBS, mqprio, taprio, and other port queue configuration.

## Risks
Only a narrow ETS layout is supported: root parent, eight bands, and a strict priority map. Unsupported layouts are rejected with `-EINVAL`. Weight-to-cost conversion is integer based and clamps to at least one before subtracting one for hardware encoding.

## Test/Build Signals
Build requires ETS offload structures. Runtime validation includes accepted `tc qdisc ... ets offload` for the supported eight-band map and visible DWRR behavior or register programming per port.
