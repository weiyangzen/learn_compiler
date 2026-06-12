# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_devlink.h

## Purpose
`ionic_devlink.h` declares the Ionic devlink lifecycle API and the firmware-update entry point used by devlink flash operations.

## Important APIs/Data Structures
The header includes `<net/devlink.h>` and declares `ionic_firmware_update()`, `ionic_devlink_alloc()`, `ionic_devlink_free()`, `ionic_devlink_register()`, and `ionic_devlink_unregister()`.

## Control Flow
The PCI probe path allocates devlink-backed `struct ionic` state, later registers the devlink object after LIF setup, and unregisters/frees it during remove or error unwind. Devlink flash callbacks call `ionic_firmware_update()` with a firmware blob and extack for user-visible errors.

## Dependencies
It depends on devlink types, `struct ionic`, `struct ionic_lif`, and Linux firmware/extack types supplied by including translation units. The firmware update implementation depends on device command registers and LIF/netdev state.

## Integration Points
`ionic_devlink.c` implements the lifecycle functions. `ionic_fw.c` implements the firmware update prototype. `ionic_bus_pci.c` calls the lifecycle functions as part of PCI probe/remove.

## Risks
The header exposes a narrow but important lifecycle contract: devlink must not be registered before LIF/netdev state exists, and it must be unregistered before those objects are freed. Firmware update callers need valid firmware data and initialized device command registers.

## Test/Build Signals
Build signals are clean prototypes across devlink, firmware, and PCI bus files. Runtime signals are successful devlink allocation/register/unregister and flash update callbacks with extack error propagation.
