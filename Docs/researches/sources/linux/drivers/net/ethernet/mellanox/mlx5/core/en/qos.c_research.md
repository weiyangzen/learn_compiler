# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/qos.c

## Purpose
Implements mlx5e QoS transmit queue lifecycle for HTB offload and firmware QoS tree setup for MQPRIO rate limiting. It bridges TC HTB commands to `htb.c` and maps leaf QoS qids to real netdev TX queues.

## Important APIs/Data Structures
`struct qos_sq_callback_params` carries private/channel pointers for HTB leaf enumeration. `struct mlx5e_mqprio_rl` stores firmware root and leaf node ids per traffic class. Public APIs include rate checking, max-leaf query, qid mapping, QoS SQ open/activate/deactivate/close, bulk queue lifecycle, qdisc reset, HTB setup dispatch, and MQPRIO rate-limit lifecycle.

## Control Flow
`mlx5e_open_qos_sq()` allocates stats storage, maps node qid to channel/local index, builds CQ/SQ params, opens a CQ and TX SQ bound to the QoS firmware node, and stores it in per-channel RCU arrays. Activation disables the netdev queue, updates `txq2sq`/stats with a write barrier, and activates the SQ. Close removes the RCU pointer, synchronizes with NAPI, and frees queue state. HTB setup validates unsupported prio/quantum fields and dispatches each TC_HTB command to `htb.c`. MQPRIO setup creates a QoS root and one leaf per TC with max-rate values.

## Dependencies
Depends on Linux qdisc/TC headers, `en.h`, `params.h`, firmware QoS helpers, and `en/htb.h`. It uses RCU, state locks, netdev queues, and mlx5e channel/SQ/CQ open helpers.

## Integration Points
Directly called by TC setup and channel open/close/activate paths. HTB leaves use these SQ APIs, while MQPRIO uses firmware QoS node ids for TC rate limiting.

## Risks
Queue mapping depends on num_channels, PTP TX timestamp flag, and DCB TC count staying stable while HTB is active. Memory barriers protect datapath `txq2sq` visibility. Partial SQ open failures leave software leaf state but no SQ, so deactivation/close paths must tolerate null SQs.

## Test/Build Signals
Test with HTB create/destroy, leaf add/delete, channel reopen, PTP enabled/disabled queue indexing, and MQPRIO rate limiting. Diagnostics include QoS debug logs and extack errors for unsupported or firmware-failed commands.
