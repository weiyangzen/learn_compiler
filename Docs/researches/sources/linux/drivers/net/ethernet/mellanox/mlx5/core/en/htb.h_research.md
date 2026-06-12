# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/htb.h

## Purpose
Declares the private mlx5e HTB offload interface used by QoS queue management and TC setup code. It hides the internal HTB tree representation while exposing operations needed to create, modify, enumerate, and destroy offloaded HTB nodes.

## Important APIs/Data Structures
The header forward-declares `struct mlx5e_htb` and `struct mlx5e_selq`, defines `MLX5E_QOS_MAX_LEAF_NODES` as 256, and declares `mlx5e_fp_htb_enumerate` callbacks that receive `(data, qid, hw_id)`. APIs cover leaf enumeration, current leaf count, classid-to-txq lookup, leaf allocation/deletion, leaf-to-inner conversion, last-child collapse, node modification, allocation/free, initialization, and cleanup.

## Control Flow
Consumers allocate `struct mlx5e_htb` with `mlx5e_htb_alloc()`, initialize it with TC HTB options and mlx5e device context, then use command-specific helpers from `qos.c`. During channel open, callers enumerate leaves to open/activate QoS SQs. Cleanup calls `mlx5e_htb_cleanup()` before freeing the object.

## Dependencies
Includes `qos.h`, which brings queue lifecycle declarations and mlx5 core types. Function signatures also depend on TC HTB offload structures, `net_device`, `mlx5_core_dev`, `mlx5e_priv`, and `netlink_ext_ack` definitions from included mlx5e headers.

## Integration Points
`qos.c` is the direct API user for TC command dispatch and queue lifecycle. The TX datapath indirectly uses `mlx5e_htb_get_txq_by_classid()` via queue selection code outside this file subset.

## Risks
The header exposes mutable HTB operations without documenting required locks; implementations warn that `state_lock` must protect qid allocation and queue lifecycle. Callers must also respect RCU lifetime constraints around classid lookups and queue enumeration.

## Test/Build Signals
Compile failures here usually show as unresolved mlx5e HTB/QoS declarations. Runtime validation is through HTB offload TC commands and channel reopen paths that exercise leaf enumeration callbacks.
