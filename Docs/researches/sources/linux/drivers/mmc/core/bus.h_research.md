# Research: sources/linux/drivers/mmc/core/bus.h

## Purpose
Defines the private MMC bus interface shared between bus implementation, core attach code, and MMC media drivers.

## Important APIs/Data Structures
- `MMC_DEV_ATTR()` is a helper macro for read-only card sysfs attributes backed by `sysfs_emit()`.
- `struct mmc_driver` wraps `struct device_driver` with MMC-card-specific `probe`, `remove`, and `shutdown` callbacks.
- Prototypes cover card allocation/add/remove and bus/driver registration.

## Control Flow
The header itself has no execution. It establishes that card attach code calls `mmc_alloc_card()` and `mmc_add_card()`, card removal calls `mmc_remove_card()`, subsystem init registers the bus, and function/media drivers register `struct mmc_driver` instances.

## Dependencies
Includes generic device and sysfs headers and forward-declares `struct mmc_host` and `struct mmc_card`. Implementations depend on `bus.c` and public MMC card/host definitions.

## Integration Points
Included by `bus.c`, `core.c`, and `block.c`. It is a private interface under `drivers/mmc/core`, not an exported userspace API.

## Risks
Changing `struct mmc_driver` affects every MMC media/function driver using the private bus. The `MMC_DEV_ATTR()` macro assumes `mmc_dev_to_card()` is visible to the translation unit using it, so include order matters.

## Test/Build Signals
Successful compilation of `mmc_core` and `mmc_block` validates these declarations. Driver registration through `mmc_register_driver()` and probing of `mmcblk` are the runtime signals that the bus contract is intact.
