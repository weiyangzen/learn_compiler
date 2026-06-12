# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/events.c

## Purpose

This file implements the general mlx5 core event dispatcher. It registers EQ notifiers for core-owned firmware events, handles temperature, port-module, and PCIe power events locally, and forwards selected firmware and software events to mlx5 consumers such as Ethernet and RDMA interfaces.

## Important APIs/Data Structures

- `struct mlx5_events` stores the device pointer, a single-threaded workqueue, EQ notifier instances, firmware and software notifier chains, port-module statistics, and PCIe work item.
- `struct mlx5_event_nb` wraps `struct mlx5_nb` with a context pointer back to `struct mlx5_events`.
- `events_nbs_ref[]` is the event registration template. It maps event types to local handlers or to `forward_event()`.
- Public firmware notifier APIs are `mlx5_notifier_register()`, `mlx5_notifier_unregister()`, and `mlx5_notifier_call_chain()`.
- Public software notifier APIs are `mlx5_blocking_notifier_register()`, `mlx5_blocking_notifier_unregister()`, and `mlx5_blocking_notifier_call_chain()`.
- `mlx5_get_pme_stats()` returns accumulated port-module status/error counters.

## Control Flow

`mlx5_events_init()` allocates `struct mlx5_events`, initializes the atomic firmware notifier chain, creates the `mlx5_events` workqueue, initializes PCIe work, initializes the blocking software notifier chain, and stores the object in `dev->priv.events`.

`mlx5_events_start()` copies each template notifier from `events_nbs_ref[]`, assigns the shared context, and registers it with the EQ layer. Local handlers then process event data directly. `any_notifier()` only logs all firmware events at debug level. `temp_warn()` decodes temperature warning bitmaps, rate-limits warning output, and optionally prints hwmon sensor names. `port_module()` decodes module status/error, updates counters, and rate-limits informational/error logs. `pcie_core()` responds to the general PCI power-change subtype by queuing `mlx5_pcie_event()`, which reads the MPEIN register and reports slot power status.

Forwarded events call `atomic_notifier_call_chain(&events->fw_nh, event, data)`. `mlx5_events_stop()` unregisters the EQ notifiers in reverse order and flushes queued work; cleanup destroys the workqueue and frees the event object.

## Dependencies

This file depends on mlx5 EQ notifier infrastructure from `lib/eq.h`, public event support from `lib/events.h`, device logging from `mlx5_core.h`, and optional sensor names through `hwmon.h` when `CONFIG_HWMON` is enabled. It reads EQE fields and register layouts through mlx5 device interface macros and uses Linux notifier chains, workqueues, and rate limiting.

## Integration Points

It is part of the mlx5 device lifecycle: allocation/init precedes EQ notifier registration, stop unregisters before cleanup. Consumers use the exported notifier registration functions to subscribe to firmware events. Driver-internal subsystems use the blocking notifier chain for software events. Port-module statistics feed diagnostic paths through `mlx5_get_pme_stats()`. PCIe power reporting integrates with firmware register access through `mlx5_core_access_reg()`.

## Risks

The same event type, notably `MLX5_EVENT_TYPE_GENERAL_EVENT`, is registered for both local handling and forwarding, so handler ordering and duplicate registration must remain intentional. `mlx5_get_pme_stats()` copies stats without locking, which is acceptable for approximate counters but not for strict snapshots. Event handlers run in notifier context, so expensive work is deferred only for PCIe status; other handlers must remain lightweight. Cleanup must stop notifiers and flush work before freeing `dev->priv.events`.

## Test/Build Signals

Build signals include exported symbols for firmware and software notifier registration and successful compilation with and without `CONFIG_HWMON`. Runtime signals include debug logs for EQE types, rate-limited high-temperature warnings, port-module plug/unplug/error logs, and PCIe slot power messages after the relevant general event. Consumers should be able to register notifiers, receive forwarded EQ events, unregister cleanly, and survive `mlx5_events_stop()` without callbacks after teardown.
