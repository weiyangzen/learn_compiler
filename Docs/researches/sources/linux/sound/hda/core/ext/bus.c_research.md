# Research: sources/linux/sound/hda/core/ext/bus.c

## Purpose
This file implements HD-audio extended bus initialization, cleanup, device removal, and driver registration wrappers for ASoC-style extended HDA codec devices.

## Important APIs/Data Structures
- `snd_hdac_ext_bus_init()` initializes the base bus, installs extended bus ops, sets bus index, and marks command DMA active.
- `snd_hdac_ext_bus_exit()` exits the base bus and warns if extended links remain.
- `snd_hdac_ext_bus_device_remove()` unregisters and drops all codec devices on the bus.
- `snd_hda_ext_driver_register()` adapts `struct hdac_driver` callbacks to Linux driver-core callbacks and sets type `HDA_DEV_ASOC`.
- `snd_hda_ext_driver_unregister()` unregisters an extended HDA driver.

## Control Flow
Extended bus init delegates to `snd_hdac_bus_init()`, then records extended ops and default bus metadata. Device removal walks the codec list safely, unregisters each codec device, and drops its device reference. Driver registration sets the HDA device type and bus, maps optional `probe`, `remove`, and `shutdown` callbacks to adapter functions, then calls `driver_register()`.

## Dependencies
The file depends on base HDA bus/device APIs, Linux driver model registration, and extended HDA type definitions from `<sound/hdaudio_ext.h>`.

## Integration Points
Extended HDA controller drivers use this init/exit layer instead of plain bus init when they need ASoC HDA codec handling. Extended codec drivers register through `snd_hda_ext_driver_register()` and bind on the same `snd_hda_bus_type` while filtering by device type.

## Risks
The code assumes a single bus index of zero, with a FIXME noting multi-bus numbering is unresolved. Exit only warns on non-empty link lists; callers must free extended links first. Callback adapters assume driver callbacks exist when installed, and driver type must match device type for bus matching.

## Test/Build Signals
Build requires `CONFIG_SND_HDA_EXT_CORE`. Runtime signals include successful extended bus initialization, ASoC HDA driver binding to `HDA_DEV_ASOC` devices, clean removal of codec devices, and no link-list warning on bus exit.
