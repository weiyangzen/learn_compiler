# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/hv_vhca.c

## Purpose
Implements a Hyper-V VHCA agent framework for mlx5. It registers for Hyper-V config block invalidations, dispatches control and invalidation callbacks to typed agents, advertises agent capabilities to the host, and writes agent data blocks.

## Important APIs/Data Structures
Public APIs are `mlx5_hv_vhca_create()`, `mlx5_hv_vhca_destroy()`, `mlx5_hv_vhca_init()`, `mlx5_hv_vhca_cleanup()`, `mlx5_hv_vhca_invalidate()`, `mlx5_hv_vhca_agent_create()`, `mlx5_hv_vhca_agent_destroy()`, `mlx5_hv_vhca_agent_write()`, and `mlx5_hv_vhca_agent_priv()`. `struct mlx5_hv_vhca` owns the device, workqueue, agent array, and mutex. `struct mlx5_hv_vhca_agent` stores type, callbacks, private data, and sequence number.

## Control Flow
Create allocates the manager and single-thread workqueue. Init registers Hyper-V invalidation callback and creates the control agent. Invalidation runs in atomic context by allocating work with `GFP_ATOMIC` and queueing to the workqueue; the worker locks the agent array and calls matching agent invalidation callbacks. The control agent reads block 0, computes capabilities from registered agents, rejects unsupported control bits, invokes agent control callbacks, acknowledges commands, and writes the block back. Agent create/destroy updates the array under mutex and triggers a control invalidation update. Agent write chunks a buffer into fixed-size data blocks at an offset based on agent type and increments sequence after all writes succeed.

## Dependencies
Depends on `hv.c` config block helpers, Hyper-V invalidation registration, kernel workqueues/mutexes, mlx5 allocation/logging, and `HV_CONFIG_BLOCK_SIZE_MAX`.

## Integration Points
Used by mlx5 features that expose statistics or control information to a Hyper-V host through VHCA config blocks. The control agent is the host-facing coordination point for capabilities and command acknowledgements.

## Risks
Agent array updates and invalidation dispatch share one mutex; callbacks run while the mutex is held, so callbacks must avoid reentrant agent registration/destruction. `mlx5_hv_vhca_agent_write()` uses `buf + total` on a `void *`, relying on compiler extension semantics. Cleanup warns if non-control agents remain. Data block offsets are derived from agent type times block size, so agent type allocation is part of the wire contract.

## Test/Build Signals
Requires Hyper-V PCI interface support. Test init/cleanup, control block capability updates, invalidation masks for individual agents, agent duplicate/type bounds rejection, data writes spanning multiple blocks, sequence increments, and cleanup with lingering agents.
