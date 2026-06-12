# Research: sources/linux/drivers/gpio/gpiolib-sysfs.c

## Purpose
This file implements the GPIO sysfs interface. It supports per-chip sysfs nodes, per-line export/unexport, per-line `direction` and `value` attributes, and, when legacy sysfs is enabled, `/sys/class/gpio` global export/unexport plus edge polling and active-low attributes.

## Important APIs/Data Structures
`struct gpiod_data` stores exported-line state: descriptor, class device, mutex, optional IRQ/polling state, direction-change permission, parent kobject, device attributes, and attribute groups. `struct gpiodev_data` stores per-chip sysfs state, exported line list, GPIO device pointer, and chip class devices.

Exported APIs are `gpiod_export()`, `gpiod_export_link()`, and `gpiod_unexport()`. Chip lifecycle APIs are `gpiochip_sysfs_register()` and `gpiochip_sysfs_unregister()`.

## Control Flow
`gpiolib_sysfs_init()` registers the `gpio` class at postcore init and then registers sysfs entries for already-created GPIO chips. Later chip registration calls `gpiochip_sysfs_register()`, which creates class devices by chip id and, with legacy support, by GPIO base. Chip sysfs `export` and `unexport` attributes parse chip-relative offsets and call `export_gpio_desc()` or `unexport_gpio_desc()`.

`gpiod_export()` verifies the descriptor is requested, marks it exported, builds dynamic attributes, optionally creates the legacy `/sys/class/gpio/gpioN` device, creates per-chip `gpio<offset>` attribute groups, and records the exported line on the chip list. Attribute handlers read/write direction and values under the line mutex. Legacy `edge` setup maps requested edge strings to IRQ trigger flags, locks the line as IRQ, requests an IRQ that calls `sysfs_notify_dirent()`, and reconfigures edge polarity when `active_low` changes. Unexport removes groups/devices, frees IRQs, clears flags, and destroys state.

## Dependencies
The file depends on sysfs/class device APIs, GPIO descriptor and chip internals, IRQ APIs for legacy edge polling, kstrto parsing, SRCU/chip guards, and uapi GPIO line-state notification constants.

## Integration Points
It integrates with GPIO provider registration, userspace sysfs ABI, legacy `/sys/class/gpio` workflows, and character-device line-state notifications via `gpiod_line_state_notify()`. `gpiod_export_link()` lets drivers add symlinks from their device sysfs directories to exported GPIO nodes when legacy sysfs exists.

## Risks
Sysfs export/unexport races with chip unregister are controlled by `sysfs_lock`, but lifetime remains sensitive because exported lines may be owned by userspace or drivers. Legacy edge polling must correctly lock/unlock GPIOs as IRQs and clear edge flags. The source snapshot contains duplicated assignment text in `gpiod_export()`, which is a build-risk signal if present in compiled source. Sysfs GPIO is legacy relative to the character-device ABI and may not be enabled in all builds.

## Test/Build Signals
Builds should cover `CONFIG_GPIO_SYSFS`, `CONFIG_GPIO_SYSFS_LEGACY`, and disabled sysfs stubs. Runtime tests should check chip class devices, chip-relative export/unexport, global legacy export/unexport, direction/value read-write behavior, edge polling notifications, active-low edge remapping, export links, and chip unregister cleanup of exported sysfs-owned lines.
