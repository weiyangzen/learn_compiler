# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/selq.c

## Purpose
Implements mlx5e transmit queue selection state and `ndo_select_queue` logic, including traffic classes, PTP special queues, and HTB class queues.

## Important APIs and Data Structures
Defines private `struct mlx5e_selq_params` and exports `mlx5e_selq_init`, cleanup, prepare/apply/cancel helpers, HTB preparation/query, and `mlx5e_select_queue`. The active parameter set is RCU-protected, while updates use a standby copy under `priv->state_lock`.

## Control Flow
Initialization installs a dummy active configuration so queue selection is safe before full setup. Prepare functions copy active to standby and adjust either channel/TC/PTP values or HTB identifiers. Apply RCU-swaps standby and active, then waits with `synchronize_net`; cancel drops a prepared update. Queue selection first handles normal queues, then HTB special queues, then PTP queues, normalizing netdev-selected queue indexes to channel indexes and applying user priority mapping.

## Dependencies
Uses Linux netdevice, RCU, skb VLAN/DSCP helpers, `en.h`, `en/ptp.h`, and `en/htb.h`. DCB support conditionally maps DSCP to user priority.

## Integration Points
The netdev queue-selection callback calls `mlx5e_select_queue`. Channel reconfiguration and HTB setup use prepare/apply helpers to update active queue geometry without racing packet transmit.

## Risks
Queue index math must avoid returning PTP or HTB queues unless explicitly selected. RCU lifetime and `state_lock` assertions are important because transmit queue selection can run concurrently with profile changes. HTB class lookup failures fall back to normal/PTP selection.

## Test/Build Signals
Build covers DCB and non-DCB variants. Runtime signals include correct queue mapping with multiple TCs, VLAN priority or DSCP trust, PTP timestamp packets, HTB classids, and profile changes without null active state crashes.
