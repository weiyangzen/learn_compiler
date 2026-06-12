# Research: sources/linux/drivers/net/ethernet/sfc/siena/efx_common.h

## Purpose
`efx_common.h` declares shared Siena lifecycle, reset, datapath, MAC, stats, I/O, MCDI logging, and port identity helpers implemented in `efx_common.c`.

## Important APIs/data structures
The header declares PCI I/O setup/teardown, NIC structure init/fini, DMA/event queue size constants, link flow-control helpers, datapath start/stop, stats access, reset workqueue creation/flush/destroy, reset scheduling/execution helpers, dummy port operations, channel scheduling inlines, optional MCDI logging functions, MAC/netdevice operations, PCI error handlers, and physical port ID/name accessors.

Important constants are `EFX_MAX_DMAQ_SIZE`, `EFX_DEFAULT_DMAQ_SIZE`, `EFX_MIN_DMAQ_SIZE`, `EFX_MAX_EVQ_SIZE`, and `EFX_MIN_EVQ_SIZE`.

## Control flow
The header defines lifecycle contracts rather than implementing them. `EFX_ASSERT_RESET_SERIALISED()` documents and enforces RTNL expectations for ready/recovery/disabled states. `efx_check_disabled()` short-circuits operations when the NIC is disabled. `efx_schedule_channel()` and `efx_schedule_channel_irq()` abstract NAPI scheduling from event or IRQ contexts.

## Dependencies
It depends on `net_driver.h` and `enum reset_type` definitions. Optional MCDI logging declarations depend on `CONFIG_SFC_SIENA_MCDI_LOGGING`.

## Integration points
`efx.c`, `efx_channels.c`, `ethtool.c`, and `ethtool_common.c` call these helpers for resets, MTU changes, stats, and MAC operations. The PCI driver in `efx.c` references `efx_siena_err_handlers`.

## Risks
Callers must honor locking comments and reset serialization, especially around `__efx_siena_reconfigure_port()` and reset down/up phases. Size constants are used by queue allocation and ethtool ring limits; changing them affects hardware resource assumptions. MCDI logging stubs must match real function signatures across configs.

## Test/build signals
Compilation validates declarations across Siena objects and optional config combinations. Runtime validation comes from reset behavior, NAPI scheduling, queue sizing through ethtool, MAC changes, MCDI logging sysfs behavior, and PCI error recovery.
