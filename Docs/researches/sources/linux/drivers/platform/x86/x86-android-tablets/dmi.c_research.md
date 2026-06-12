# Research: sources/linux/drivers/platform/x86/x86-android-tablets/dmi.c

## Purpose
Defines the DMI match table that selects board-specific fixup descriptors for x86 tablets that shipped with Android and broken DSDTs.

## Important APIs/Data Structures
Exports `x86_android_tablet_ids[]`, an `__initconst` `struct dmi_system_id` array. Each entry matches DMI vendor/product/board/BIOS fields and stores a `driver_data` pointer to a board-specific `struct x86_dev_info`, such as Acer, Asus, Lenovo, Chuwi, Xiaomi, Vexia, and other tablet descriptors.

## Control Flow
The core driver calls `dmi_first_match(x86_android_tablet_ids)` during platform-bundle probe. The matched entry's `driver_data` becomes the authoritative descriptor used to instantiate fixup devices.

## Dependencies
Depends on Linux DMI APIs, init annotations, module device-table generation, and declarations in `x86-android-tablets.h` for all referenced board descriptors.

## Integration Points
Integrates all board files with `core.c`. `MODULE_DEVICE_TABLE(dmi, x86_android_tablet_ids)` enables DMI-based module autoloading where supported.

## Risks
Many devices have generic DMI strings, so entries often add BIOS date/version/SKU constraints. Entry order matters where broad matches could catch variants; comments explicitly note cases where a more specific Lenovo match must precede a broader one. Incorrect `driver_data` pointers instantiate the wrong hardware set.

## Test/Build Signals
Build/link validation catches missing board descriptor symbols. Runtime validation includes `dmi_first_match()` selecting the expected entry and only the intended board fixups appearing on matching tablets.
