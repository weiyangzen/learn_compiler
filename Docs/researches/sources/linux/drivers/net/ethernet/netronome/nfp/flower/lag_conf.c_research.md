# Research: sources/linux/drivers/net/ethernet/netronome/nfp/flower/lag_conf.c

## Purpose
`flower/lag_conf.c` manages Flower LAG/bond offload configuration. It tracks Linux bond masters made from NFP representors, assigns firmware group IDs, sends batched LAG configuration control messages, handles firmware retransmission/sync requests, and provides LAG action metadata to flow compilation.

## Important APIs/data structures
`struct nfp_flower_cmsg_lag_config` is the firmware payload for LAG config messages. It carries control flags, TTL, packet number, batch version, group ID, group instance, and active member port IDs.

`struct nfp_fl_lag_group` tracks one bond master: assigned group ID, instance number, master netdev, dirty/offloaded/remove/destroy flags, and slave count. The surrounding `struct nfp_fl_lag` state supplies the delayed work, lock, IDA allocator, group list, retransmission SKB queue, packet number, batch version, and reset flag.

Public APIs include `nfp_flower_lag_populate_pre_action()`, `nfp_flower_lag_get_info_from_netdev()`, `nfp_flower_lag_get_output_id()`, `nfp_flower_lag_unprocessed_msg()`, `nfp_flower_lag_netdev_event()`, `nfp_flower_lag_reset()`, `nfp_flower_lag_init()`, and `nfp_flower_lag_cleanup()`.

## Control flow
Netdev events detect bond membership and lower-state changes. `NETDEV_CHANGEUPPER` checks whether the bond can be offloaded: all slaves must be NFP representors from the same app and the bond mode/hash must be firmware-supported. It creates or updates a group, marks it dirty, and schedules delayed work. `NETDEV_CHANGELOWERSTATE` updates per-representor LAG link/TX flags and marks the group dirty. Unregister schedules removal and destruction.

The delayed worker walks groups under lock. For removals it sends a zero-member config. For dirty groups it rebuilds the active member list from bond slaves whose link and TX flags are set, sends a config message, and clears dirty on success. A batch starts by incrementing the batch version and setting `FIRST`; after one or more member messages, a reserved sync group with `SWITCH|LAST` ends the batch. Reset messages set `RESET` and end the batch immediately.

Firmware can send LAG control messages back. DATA messages may be stored for retransmission, XON sends stored messages, and SYNC purges stored messages, marks all groups dirty, sends reset, and schedules a full resync.

## Dependencies
This file depends on bond/LAG netdev helpers, NFP representor helpers, Flower CMSG allocation/TX, delayed work, IDA allocation, SKB queues, and the pre-LAG action format from `cmsg.h`.

## Integration points
`action.c` calls `nfp_flower_lag_populate_pre_action()` and `nfp_flower_lag_get_output_id()` when compiling LAG outputs. Tunnel neighbor code can request LAG version/instance through `nfp_flower_lag_get_info_from_netdev()`. `main.c` initializes, resets, cleans up, and routes netdev events into this module when firmware enables LAG.

## Risks
Group IDs are limited to 1..31, so many bonds cannot all be offloaded. The worker assumes bond slave count remains stable between notification and processing; if not, it skips until later events settle. Retransmission storage is capped at `NFP_FL_LAG_RETRANS_LIMIT`; excess messages are dropped and rely on firmware resync. Batch version zero and the low bit are reserved by firmware, so version arithmetic must preserve those constraints. Removing/destroying groups while work is pending requires the mutex and delayed-work cancellation discipline used here.

## Test/build signals
Runtime signals include warnings for unsupported bond modes/hash types, no group IDs, failed config/delete messages, retransmission overflow, and reset allocation failure. Tests should cover bond create/delete, active-backup and supported hash modes, lower link/TX state changes, LAG output action compilation, firmware DATA/XON/SYNC handling, and cleanup with outstanding groups.
