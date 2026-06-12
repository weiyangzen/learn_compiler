# Research: sources/linux/net/core/netdev_config.c

## Purpose
`netdev_config.c` renders and validates per-RX-queue configuration for devices that support queue management. It combines driver defaults with memory-provider overrides stored on an RX queue.

## Important APIs/Data Structures
- `struct netdev_queue_config` is the output configuration object filled for drivers.
- `netdev_queue_config()` is the exported helper drivers use to fetch the effective configuration for one RX queue.
- `netdev_queue_config_validate()` validates the effective configuration and reports errors through `struct netlink_ext_ack`.
- `dev->queue_mgmt_ops->ndo_default_qcfg` supplies driver defaults.
- `dev->queue_mgmt_ops->ndo_validate_qcfg` optionally validates defaults and overrides.
- `struct pp_memory_provider_params` from `__netif_get_rx_queue(dev, rxq_idx)->mp_params` supplies memory-provider overrides such as `rx_page_size`.

## Control Flow
`__netdev_queue_config()` chooses a validation callback, clears the output struct, asks the driver for defaults when available, and validates those defaults. It then applies queue memory-provider overrides from the target RX queue and validates the final effective configuration. `netdev_queue_config()` runs the same flow without validation, while `netdev_queue_config_validate()` enables validation and extack reporting.

## Dependencies
The file depends on `<linux/netdevice.h>`, `net/netdev_queues.h`, `net/netdev_rx_queue.h`, and private `"dev.h"` access to `__netif_get_rx_queue()`. It assumes the caller supplies a valid RX queue index and that `dev->queue_mgmt_ops` is meaningful for managed queues.

## Integration Points
`netdev_rx_queue.c` calls this helper before and after changing memory-provider state so it can reconfigure the hardware queue with old and new effective settings. Drivers can also call `netdev_queue_config()` directly when starting or restarting queues.

## Risks
The helper assumes queue-management ops and RX queue state are stable under the caller's locking. Memory-provider overrides are applied after driver defaults, so driver validation must understand both default-only and override-influenced configurations. If a driver forgets to provide validation for a supported parameter, invalid user-requested memory-provider settings may reach queue reconfiguration.

## Test/Build Signals
Build signals are exported symbols `netdev_queue_config` and `netdev_queue_config_validate`. Runtime signals are extack failures from driver validation, successful RX queue restart/reconfiguration through `netdev_rx_queue_reconfig()`, and memory-provider open paths that reject unsupported `rx_page_size`.
