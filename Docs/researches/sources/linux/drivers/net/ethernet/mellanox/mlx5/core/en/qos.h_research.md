# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/qos.h

## Purpose
Declares mlx5e QoS queue lifecycle, HTB setup, and MQPRIO rate-limit APIs.

## Important APIs/Data Structures
Defines `BYTES_IN_MBIT`, forward-declares key mlx5e types, and exposes QoS SQ open/activate/deactivate/close functions, bulk channel queue lifecycle helpers, `mlx5e_qid_from_qos()`, `mlx5e_htb_setup_tc()`, and opaque `struct mlx5e_mqprio_rl` lifecycle helpers.

## Control Flow
HTB setup uses this API to create firmware QoS nodes and SQs per leaf. Channel lifecycle uses bulk open/activate/deactivate/close helpers when HTB is active. MQPRIO callers allocate/init a rate-limit tree, query per-TC node IDs, and cleanup/free it.

## Dependencies
Includes `linux/mlx5/driver.h` and depends on Linux netdev queue and TC HTB types through function signatures.

## Integration Points
Used by `htb.c`, `qos.c`, and mlx5e channel/TC setup code outside this subset. It also provides the qid mapping used by datapath queue selection.

## Risks
The API assumes caller-side serialization, typically `priv->state_lock`, for queue array mutations. `mlx5e_qid_from_qos()` embeds queue-layout policy and must stay aligned with netdev queue setup.

## Test/Build Signals
Compile validates queue lifecycle signatures across HTB and channel code. Runtime checks include HTB offload with queue reopen and MQPRIO rate-limit setup.
