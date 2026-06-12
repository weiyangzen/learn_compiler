# Research: sources/linux/include/linux/mlx5/transobj.h

## Purpose

This header declares mlx5 transport object management APIs. It covers transport domains, receive queues, send queues, TIR/TIS objects, receive queue tables, and hairpin queue pairs that connect one device/function's transmit path to another receive path.

## Important APIs/Data Structures

- Transport domain APIs allocate and deallocate a `tdn`.
- RQ APIs create, modify, destroy, and query receive queues by `rqn`.
- SQ APIs create, modify, destroy, query, and query state for send queues by `sqn`.
- TIR/TIS APIs create, modify, and destroy transport interface receive/send objects.
- RQT APIs create, modify, and destroy receive queue tables.
- `struct mlx5_hairpin_params` configures hairpin log data size, packet count, queue counter, and number of channels.
- `struct mlx5_hairpin` stores function and peer devices, channel count, RQN/SQN arrays, and a `peer_gone` state flag.
- `mlx5_core_hairpin_create()`, `mlx5_core_hairpin_destroy()`, and `mlx5_core_hairpin_clear_dead_peer()` manage hairpin resources.

## Control Flow

The exposed lifecycle is explicit and resource-number based. Callers allocate/create a transport object, use the returned object number in subsequent modify/query operations, and destroy it when done. Hairpin setup creates paired receive/send resources across `func_mdev` and `peer_mdev`; destruction tears them down, and `clear_dead_peer()` handles peer disappearance without assuming both sides remain live.

## Dependencies

The file includes `<linux/mlx5/driver.h>` for `struct mlx5_core_dev` and command infrastructure types. The command input buffers are raw `u32 *` arrays whose formats are defined by mlx5 firmware command layouts outside this header.

## Integration Points

Transport objects are used by mlx5 Ethernet receive/transmit steering, flow tables, RSS/RQT configuration, offload queues, and hairpin forwarding. TIR/TIS objects connect packet steering decisions to queue resources, while RQT maps traffic to one or more receive queues.

## Risks

Raw command buffers are flexible but easy to misuse: wrong sizes, missing fields, or invalid modify masks can fail firmware commands. Resource lifetimes must be balanced to prevent firmware leaks. Hairpin resources span two devices, so peer removal and partial setup failure need careful unwind. SQ/RQ state queries must tolerate asynchronous hardware state changes.

## Test/Build Signals

Compilation verifies driver type availability. Functional tests should create/modify/query/destroy each object type, cover invalid command buffers and firmware failures, exercise RQT fanout changes, and test hairpin creation/destruction plus peer-loss cleanup.
