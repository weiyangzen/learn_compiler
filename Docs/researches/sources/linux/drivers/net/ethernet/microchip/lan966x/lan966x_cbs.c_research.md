# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_cbs.c

## Purpose
This file implements Credit-Based Shaper offload for LAN966x traffic classes through the kernel `tc-cbs` offload API.

## Important APIs/Data Structures
The exported functions are `lan966x_cbs_add` and `lan966x_cbs_del`. Inputs are `struct lan966x_port` and `struct tc_cbs_qopt_offload`. Hardware scheduler element indices are computed from `SE_IDX_QUEUE`, `port->chip_port`, `NUM_PRIO_QUEUES`, and `qopt->queue`.

## Control Flow
Add validates CBS parameters, converts idleslope and credit values into hardware CIR and burst units, checks field widths, enables AVB/frame mode in `QSYS_SE_CFG`, and writes `QSYS_CIR_CFG`. Delete computes the same scheduler element, disables frame mode, and clears rate/burst.

## Dependencies
It depends on `lan966x_main.h` for register access macros, scheduler constants, and TC type definitions. It also depends on hardware QSYS register definitions from generated LAN966x register headers.

## Integration Points
`lan966x_tc_setup` in the broader driver calls these functions when the network stack installs or removes CBS qdiscs on a port queue.

## Risks
Hardware field limits can reject otherwise valid software CBS parameters. The conversion from credit and slopes to burst size uses integer arithmetic, so precision and overflow boundaries matter. Delete writes `SE_AVB_ENA` with value one while clearing frame mode, so behavior depends on hardware interpretation of the paired fields.

## Test/Build Signals
Build requires traffic-control offload structures and QSYS register macros. Runtime validation includes `tc qdisc add ... cbs offload 1`, rejection of invalid slopes/credits, and expected QSYS shaper behavior per queue.
