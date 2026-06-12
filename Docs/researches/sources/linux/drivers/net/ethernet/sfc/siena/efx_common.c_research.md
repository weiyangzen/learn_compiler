# Research: sources/linux/drivers/net/ethernet/sfc/siena/efx_common.c

## Purpose
`efx_common.c` implements shared Siena NIC lifecycle behavior: reset workqueue management, MAC reconfiguration, netdevice feature changes, link notification, MTU/XDP sizing, hardware monitoring, datapath start/stop, port reconfiguration, reset scheduling/execution, structure and PCI I/O initialization, MCDI logging sysfs, PCI error recovery, encapsulation offload validation, and physical port identity helpers.

## Important APIs/data structures
Public APIs include `efx_siena_create_reset_workqueue()`, `efx_siena_schedule_reset()`, `efx_siena_reset()`, `efx_siena_reset_down()`, `efx_siena_reset_up()`, `efx_siena_start_all()`, `efx_siena_stop_all()`, `efx_siena_change_mtu()`, `efx_siena_set_mac_address()`, `efx_siena_set_rx_mode()`, `efx_siena_set_features()`, `efx_siena_net_stats()`, `efx_siena_init_struct()`, `efx_siena_fini_struct()`, `efx_siena_init_io()`, `efx_siena_fini_io()`, `efx_siena_features_check()`, and PCI error handlers `efx_siena_err_handlers`.

Key state includes `struct efx_nic` fields for `state`, `reset_pending`, `port_enabled`, `port_initialized`, `mac_lock`, `filter_sem`, `stats_lock`, `workqueue`, RX buffer geometry, and PCI BAR mappings. The file also exports loopback mode names used by `LOOPBACK_MODE()`.

## Control flow
`efx_siena_start_all()` starts the port, computes and starts the datapath, schedules monitoring, polls link state, and starts stats collection if the netdev is running and no reset is pending. `efx_siena_stop_all()` updates and stops stats, disables port work, disables TX, and stops the datapath.

Reset scheduling maps reset reasons to methods, sets `reset_pending`, switches MCDI to polling, and queues work only if the NIC is ready. Reset work chooses the highest pending reset, handles BIST wait or recovery attempts, takes RTNL, and calls `efx_siena_reset()`. Reset execution detaches the device, tears down hardware/software state, calls the NIC-type reset hook, clears covered pending bits, restores PCI bus mastering, reinitializes hardware, restores filters/SR-IOV/tunnel ports, and either restarts or disables the device.

Structure initialization prepares locks, work items, MCDI/RSS defaults, queue sizes, channel structures, and a per-NIC workqueue. I/O initialization enables PCI, sets DMA mask, requests and maps the memory BAR; teardown unmaps and releases resources.

## Dependencies
This file depends on `net_driver.h`, `efx_common.h`, `efx_channels.h`, `efx.h`, MCDI helpers, `selftest.h`, TX/RX common helpers, `nic.h`, `mcdi_port_common.h`, `io.h`, `mcdi_pcol.h`, Linux netdevice, PCI, workqueue, GRE/UDP tunnel, XDP, and optional EEH APIs.

## Integration points
`efx.c` calls structure/I/O init and finalization, start/stop, reset, and PCI error handlers. Ettool calls MAC, pause, MTU, stats, reset, module EEPROM, and feature paths. Channel code is invoked by datapath start/stop. NIC-type callbacks provide hardware-specific operations.

## Risks
Reset locking is complex: `mac_lock` and `filter_sem` are acquired in reset-down and must always be released by reset-up. `reset_pending` bit semantics depend on reset method ordering in `enum reset_type`. MTU changes and XDP require RX buffer sizing to fit within page constraints. PCI error handling disables devices and relies on later reset/resume ordering. Encapsulation offload checks must conservatively reject unsupported GRE/UDP tunnel cases to avoid bad checksums or TSO.

## Test/build signals
Build signals include config coverage for MCDI logging, RFS, EEH, and SR-IOV paths. Runtime signals include link up/down messages, MTU changes with and without XDP, reset logs, watchdog-triggered resets, PCI error recovery callbacks, sysfs `mcdi_logging` creation when enabled, stats stability, and correct offload feature behavior for encapsulated packets.
