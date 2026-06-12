# Research: sources/linux/drivers/rapidio/rio.c

## Purpose
`rio.c` implements the RapidIO subsystem core services: global net/device/mport registration, local and remote config-space helpers, mailbox and doorbell resource ownership, port-write handling, route-table wrappers, optional DMA-engine wrappers, scan registration, and mport lifecycle management.

## Important APIs/Data Structures
- Global lists: `rio_devices`, `rio_nets`, `rio_mports`, and `rio_scans`.
- `struct rio_pwrite` stores per-mport port-write callbacks.
- Exported device/net APIs: `rio_alloc_net()`, `rio_add_net()`, `rio_free_net()`, `rio_add_device()`, `rio_del_device()`, `rio_register_mport()`, and `rio_unregister_mport()`.
- Messaging APIs: `rio_request_inb_mbox()`, `rio_release_inb_mbox()`, `rio_request_outb_mbox()`, and `rio_release_outb_mbox()`.
- Doorbell and port-write APIs: `rio_request_inb_dbell()`, `rio_release_inb_dbell()`, `rio_request_outb_dbell()`, `rio_add_mport_pw_handler()`, `rio_request_inb_pwrite()`, and `rio_inb_pwrite_handler()`.
- Route APIs: `rio_route_add_entry()`, `rio_route_get_entry()`, and `rio_route_clr_table()`.
- Scan APIs: `rio_register_scan()`, `rio_mport_scan()`, and `rio_init_mports()`.

## Control Flow
- Mport drivers call `rio_mport_initialize()` and `rio_register_mport()`; the core assigns ids, attaches existing scan ops, initializes lists/locks, and registers the mport device.
- Scan registration through `rio_register_scan()` records scan backends and attaches them to matching mports. `rio_init_mports()` runs enumeration synchronously for host-owned mports and schedules discovery work for non-enumerating mports.
- Device and net registration moves objects into kernel device model lists under `rio_global_list_lock`; removal reverses list membership and frees switch route-table state.
- Mailbox/doorbell requests allocate `struct resource` ranges, reserve them against mport or device resource trees, install callbacks, and delegate hardware open/close work to mport ops.
- Port-write handling first offers messages to device-specific and mport-specific callbacks, then performs default switch EM processing, route failure tracing, link insertion/removal handling, ackID recovery, EM status clearing, and port lockout changes.
- Route wrappers optionally take device locks, serialize on `rswitch->lock`, call switch-specific ops if installed, or fall back to standard RapidIO route registers.

## Dependencies
- `struct rio_mport` hardware operation callbacks for config, mailbox, memory mapping, port-write enablement, query, and optional DMA.
- RapidIO register definitions and object model from `<linux/rio.h>`, `<linux/rio_drv.h>`, and `<linux/rio_regs.h>`.
- Switch drivers populate `struct rio_switch_ops`.
- Optional `CONFIG_RAPIDIO_DMA_ENGINE` uses DMAengine APIs.
- Internal declarations in `rio.h` and sysfs groups from `rio-sysfs.c`.

## Integration Points
- Fabric enumeration/discovery in `rio-scan.c` relies on these exported helpers.
- Switch drivers install route and EM handlers used by route wrappers and port-write handling.
- `rio_cm.c` uses mailbox services, mport registration, and RapidIO device notifications.
- Sysfs scan and config access enter the same core scan and config paths.
- Mport hardware drivers integrate through `port->ops`.

## Risks
- Many paths assume mport operation callbacks have correct hardware semantics; incorrect callbacks can corrupt resource tracking.
- `rio_inb_pwrite_handler()` performs recovery under degraded link conditions and may have stale route or `nextdev` information.
- Route operations use module references around switch ops, but switch removal and concurrent route operations still depend on lock discipline.
- Some resource release paths return errors after partially clearing callbacks or freeing resources.
- `rio_init_mports()` keeps enumeration results even if discovery work allocation fails.

## Test/Build Signals
- Numerous `EXPORT_SYMBOL_GPL` entries show this file is the core ABI for other RapidIO modules.
- Runtime logs include mport registration, scan/discovery, port-write recovery, and route/access debug output.
- Build variants should cover `CONFIG_RAPIDIO_DMA_ENGINE` and `CONFIG_RAPIDIO_ENABLE_RX_TX_PORTS`.
- Functional tests need mport drivers that exercise mailbox, doorbell, route, port-write, scan, and unregister paths.
