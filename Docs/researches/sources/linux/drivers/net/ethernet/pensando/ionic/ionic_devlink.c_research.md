# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_devlink.c

## Purpose
`ionic_devlink.c` implements devlink support for the Ionic Ethernet driver, exposing firmware/ASIC/serial information and firmware flash update through the kernel devlink interface.

## Important APIs/Data Structures
`ionic_dl_flash_update()` delegates devlink flash requests to `ionic_firmware_update()`. `ionic_dl_info_get()` reports running firmware version, fixed ASIC ID, fixed ASIC revision, and serial number. `ionic_dl_ops` binds those callbacks. Lifecycle helpers are `ionic_devlink_alloc()`, `ionic_devlink_free()`, `ionic_devlink_register()`, and `ionic_devlink_unregister()`.

## Control Flow
PCI probe allocates `struct ionic` as devlink private data via `ionic_devlink_alloc()`. After LIF initialization, `ionic_devlink_register()` configures a physical devlink port, registers it, associates the netdev with the devlink port, and registers the devlink instance. User devlink info requests read cached device info from `ionic->idev`. Flash update requests pass the firmware image to `ionic_fw.c`. Remove unregisters the devlink instance and port, then frees the devlink object.

## Dependencies
The file depends on Linux devlink, module/netdevice headers, Ionic core state, bus info, LIF state, and firmware update declaration from `ionic_devlink.h`.

## Integration Points
`ionic_bus_pci.c` owns allocation, registration, unregister, and free sequencing. `ionic_fw.c` implements `ionic_firmware_update()`. `ionic_dev.c` populates `idev->dev_info` fields reported by `info_get`. The netdev is linked to `ionic->dl_port` for devlink-port association.

## Risks
Devlink registration happens after LIF initialization; unwind paths must unregister the port before freeing LIF/netdev state. Flash update assumes `ionic->lif` is valid and firmware command registers are available. Info strings must be initialized before `info_get`; failed or partial setup could expose empty values if called too early.

## Test/Build Signals
Build requires `NET_DEVLINK`, selected by Kconfig. Runtime signals include `devlink dev info` showing firmware, ASIC ID/revision, and serial; `devlink dev flash` invoking firmware update; correct devlink port association with the netdev; and clean unregister on remove/error unwind.
