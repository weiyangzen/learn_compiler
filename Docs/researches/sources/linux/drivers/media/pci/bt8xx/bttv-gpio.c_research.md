# Research: sources/linux/drivers/media/pci/bt8xx/bttv-gpio.c

## Purpose
Implements the internal `bttv-sub` bus for bt8xx GPIO-oriented subdrivers and provides shared GPIO register access helpers for the bttv driver family.

## Important APIs/Data Structures
`bttv_sub_bus_type` supplies match/probe/remove callbacks. `bttv_sub_add_device()` and `bttv_sub_del_devices()` manage `struct bttv_sub_device` instances attached to a `struct bttv_core`. `bttv_sub_register()` and `bttv_sub_unregister()` expose driver registration for `struct bttv_sub_driver`. GPIO APIs are `bttv_gpio_inout()`, `bttv_gpio_read()`, `bttv_gpio_write()`, and `bttv_gpio_bits()`.

## Control Flow
Subdevice matching compares the beginning of `dev_name(dev)` with the driver's `wanted` prefix. Adding a subdevice allocates a `bttv_sub_device`, sets parent, bus, release callback, name suffix from card number, registers it, and links it onto `core->subs`. Deletion unregisters and unlinks all subdevices. GPIO direction and masked writes take `btv->gpio_lock`, read/modify/write Bt848 GPIO registers, then release the lock; raw read/write helpers access the data register directly.

## Dependencies
Depends on the Linux driver core, device model bus registration performed by `bttv-driver.c`, Bt848 register macros and `btread`/`btwrite` helpers from `bttvp.h`, and the `struct bttv_core`/subdriver declarations in `bttv.h`.

## Integration Points
The core driver registers `bttv_sub_bus_type` at module init and creates `dvb` subdevices for DVB-capable boards. Other bt8xx modules can register a `bttv_sub_driver` to bind to these logical devices. GPIO helpers are used by card setup, audio routing, IR support, legacy exports, and board-specific hooks.

## Risks
The bus match is prefix-based, so overly broad `wanted` strings can bind unintended subdevices. `bttv_gpio_write()` writes the whole data register without locking or masking; callers must know when that is safe. Register access assumes the containing `struct bttv` is alive, so subdevices must be removed before MMIO teardown.

## Test/Build Signals
Build requires the bttv private header and driver core support. Runtime signals are successful `bus_register()` from the core module, subdevice add/remove logs, driver bind callbacks firing for matching prefixes, and stable GPIO direction/value behavior under concurrent card/audio/IR access.
