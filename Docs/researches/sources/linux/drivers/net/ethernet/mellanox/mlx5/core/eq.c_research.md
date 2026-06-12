# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/eq.c

## Purpose
This file implements mlx5 event queue management. It creates, maps, arms, polls, and destroys asynchronous and completion EQs; dispatches async events through notifier chains; maps CQs to completion EQs; allocates IRQ vectors and affinity; supports command EQ recovery; and exposes generic EQ APIs for other mlx5 consumers.

## Important APIs/Data Structures
- `struct mlx5_eq_table` stores completion EQs and IRQs in xarrays, async/page/cmd EQs, notifier chains per event type, CQ error notifier, creation locks, IRQ table, control IRQ, optional RFS rmap, and used CPU mask.
- Completion handling uses `mlx5_eq_comp_int`, `mlx5_eq_cq_get`, `mlx5_eq_add_cq`, and `mlx5_eq_del_cq`.
- Async handling uses `mlx5_eq_async_int`, `mlx5_cmd_eq_recover`, notifier registration, and event masks from `gather_async_events_mask`.
- Lifecycle APIs include `mlx5_eq_table_init/cleanup/create/destroy`, `mlx5_eq_enable/disable`, `mlx5_comp_eqn_get`, `mlx5_comp_irqn_get`, `mlx5_comp_vectors_max`, and generic `mlx5_eq_create_generic/destroy_generic`.

## Control Flow
EQ table init allocates the table, initializes notifier heads, locks, xarrays, IRQ table reference, and debugfs state. Table create computes the maximum completion EQ count, creates async EQs sharing a control IRQ, and allocates an RFS CPU rmap when configured.

`create_map_eq` allocates the EQ buffer, initializes owner bits, fills create-EQ command input with event masks, interrupt vector, UAR page, page list, and creates the EQ in firmware. `mlx5_eq_enable` attaches an IRQ notifier and arms the EQ by updating the consumer index.

Completion interrupts call `mlx5_eq_comp_int`, which drains owned EQEs up to `MLX5_EQ_POLLING_BUDGET`, extracts CQN, looks up and holds the CQ, invokes its completion callback, advances the EQ consumer index, and rearms. Async interrupts call notifier chains for the specific event type and `NOTIFY_ANY`.

Completion EQs are allocated lazily by vector through `mlx5_comp_eqn_get`: request an IRQ, create and enable the EQ, store it in the xarray, and return the EQN. Destroy tears down all completion EQs, rmap, async EQs, notifiers, and IRQs.

## Dependencies
The file depends on mlx5 command execution, flow buffer/page-frag helpers, IRQ allocation/notification, PCI vector handling, xarray/radix tree, notifier chains, tasklets, devlink params, E-Switch capability checks, FPGA/clock/tracer/devlink/IPsec capability providers, and optional RFS accel CPU rmap support.

## Integration Points
- CQ creation code registers CQs in an EQ's CQ radix tree so completion EQEs can invoke CQ callbacks.
- Command interface switches between polling and event mode around cmd EQ creation/destruction.
- Device event consumers register `mlx5_nb` notifiers through `mlx5_eq_notifier_register`.
- Ethernet/RDMA/vDPA and other mlx5 consumers request completion EQ numbers or generic EQs.
- Devlink driverinit params can override async and completion EQ depths.

## Risks
- EQ polling budget must remain below spare EQE sizing assumptions or consumer-index updates may arrive too late.
- IRQ allocation differs for PCI functions and subfunctions; CPU affinity and shared IRQ accounting must stay consistent.
- Async event masks are capability-dependent, and missing a bit can silently suppress important firmware notifications.
- CQ lookup uses RCU/refcounting; callbacks must not race with CQ destruction.
- Command EQ recovery runs with IRQ-save locking behavior, unlike normal IRQ handler paths.

## Test/Build Signals
Build with and without RFS accel and on configurations that include SF support. Runtime signals include successful driver probe/remove, lazy completion vector allocation, command event mode operation, CQ error logging, async event notifier delivery, devlink EQ size parameter handling, and clean teardown with all xarrays empty.
