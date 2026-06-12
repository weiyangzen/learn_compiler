# Research: sources/linux/include/linux/of_device.h

## Purpose
Declares OF-aware device matching, modalias/uevent generation, DMA configuration, and bus ID helpers for the Linux device model.

## Important APIs/data structures
Important APIs include `of_match_device`, `of_driver_match_device`, `of_device_modalias`, `of_device_uevent`, `of_device_uevent_modalias`, `of_dma_configure_id`, `of_dma_configure`, and `of_device_make_bus_id`.

## Control flow
Bus or driver code matches a device's OF node against a driver's `of_match_table`, emits module aliases and uevents for userspace autoloading, configures DMA from DT properties, and derives stable bus IDs.

## Dependencies
Depends on `<linux/device/driver.h>`, `struct device`, `struct device_driver`, OF match tables, kobject uevent environment, and `CONFIG_OF`.

## Integration points
Integrates Device Tree matching with driver core probing, module autoloading, and DMA setup.

## Risks
Drivers must not assume a match exists in non-OF builds. DMA configuration can be skipped or forced incorrectly if node identity or optional ID parameters are wrong.

## Test/build signals
Build signals include drivers compiling against both real and stub helpers. Runtime signals include matched `compatible` entries, emitted modalias strings, and expected DMA masks/coherency on probed devices.
