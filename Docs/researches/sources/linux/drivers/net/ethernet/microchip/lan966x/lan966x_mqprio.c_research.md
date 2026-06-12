# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_mqprio.c

## Purpose
This file implements minimal MQPRIO offload support for LAN966x netdev traffic classes.

## Important APIs/Data Structures
The exported functions are `lan966x_mqprio_add` and `lan966x_mqprio_del`. It uses `NUM_PRIO_QUEUES` and netdev traffic-class helpers.

## Control Flow
Add accepts only a traffic-class count equal to the hardware queue count. It configures the netdev with that many TCs and maps each TC to one queue with matching offset. Delete resets the netdev traffic-class configuration.

## Dependencies
It depends on `lan966x_main.h` for queue constants and `struct lan966x_port`, plus netdevice TC helper APIs.

## Integration Points
The LAN966x TC setup path calls this file when MQPRIO offload is requested or removed. The resulting netdev TC layout is used by qdisc/queue selection and related scheduler offloads.

## Risks
No partial TC counts or custom queue layouts are supported. Add updates netdev TC state only; hardware scheduling details are handled by other files, so callers must pair MQPRIO with compatible queue configuration when needed.

## Test/Build Signals
Runtime validation includes `tc qdisc add ... mqprio hw 1` with exactly eight TCs succeeding, other counts failing with a netdev error, and delete restoring default TC state.
