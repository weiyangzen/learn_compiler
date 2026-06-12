# Research: sources/linux/drivers/mmc/core/bus.c

## Purpose
Implements the MMC card bus type used by the driver model. It registers cards as devices, registers MMC media drivers such as `mmcblk`, emits card uevents/modaliases, handles PM/shutdown dispatch, and manages card lifetime.

## Important APIs/Data Structures
- `mmc_bus_type` is the private `bus_type` named `mmc`.
- `struct mmc_driver` instances are wrapped around `struct device_driver` and registered through `mmc_register_driver()`.
- `mmc_alloc_card()`, `mmc_add_card()`, and `mmc_remove_card()` create, publish, and remove `struct mmc_card` devices.
- The `type` sysfs attribute reports MMC, SD, SDIO, or SD combo card type.

## Control Flow
`mmc_register_bus()` registers the bus during MMC core init. Protocol attach code allocates a card, fills identification fields, then calls `mmc_add_card()`. Add assigns a device name, logs card type/speed, creates card debugfs, attaches a child OF node, enables async suspend, adds the device, marks it present, and may register undervoltage notification. Driver binding invokes `mmc_bus_probe()` and `mmc_bus_remove()` to call the matching `mmc_driver` callbacks. Shutdown stops the host and forwards bus-specific shutdown. Remove deletes debugfs/device state, disables CQE if needed, drops OF references, and releases the device.

## Dependencies
Uses Linux driver core, sysfs, PM runtime/system PM helpers, OF, MMC public card/host headers, private card/core/host headers, SDIO CIS cleanup, and debugfs helpers declared in `core.h`.

## Integration Points
`core.c` calls `mmc_register_bus()`/`mmc_unregister_bus()` at subsystem init/exit. `block.c` registers an `mmc_driver` on this bus. Uevents include `MODALIAS=mmc:block` for non-SDIO cards, triggering the block driver module.

## Risks
Bus callbacks assume `host->bus_ops` is valid during PM and shutdown. Card lifetime depends on correct device reference handling and `mmc_release_card()` freeing SDIO CIS/info data once the final reference drops. The displayed source contains an extra brace around `mmc_unregister_driver()`, which would be a compile blocker if present in the active tree.

## Test/Build Signals
Build should export `mmc_register_driver` and `mmc_unregister_driver` and link into `mmc_core`. Runtime signals include `mmc` bus registration, card add/remove logs, `type` sysfs output, correct uevents for SDIO and block-capable cards, successful `mmcblk` probing, and clean suspend/resume/shutdown dispatch.
