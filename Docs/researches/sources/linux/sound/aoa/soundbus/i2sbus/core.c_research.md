# Research: sources/linux/sound/aoa/soundbus/i2sbus/core.c

## Purpose
`core.c` is the macio/Open Firmware probe layer for Apple AOA I2S soundbus devices. It discovers usable `i2s-*` child nodes, maps I2S and DBDMA resources, installs interrupts, creates `soundbus_dev` instances, and coordinates suspend/resume with attached codec drivers.

## Important APIs/Data Structures
- `i2sbus_drv` is the `macio_driver` registered by module init/exit.
- `i2sbus_add_dev()` builds an `i2sbus_dev`, including `soundbus_dev`, MMIO resources, IRQ names, DMA rings, and bus number.
- `alloc_dbdma_descriptor_ring()` and `free_dbdma_descriptor_ring()` allocate aligned coherent DBDMA command memory through the parent PCI device.
- `i2sbus_get_and_fixup_rsrc()` compensates for K2-era Apple device-tree resource layout quirks.
- `i2sbus_release_dev()` tears down mappings, resources, IRQs, control registration, OF node references, locks, and memory.
- `force` is a module parameter allowing attachment when layout metadata is absent.

## Control Flow
Module load registers the macio driver. Probe initializes the I2S control layer, iterates compatible child nodes, and calls `i2sbus_add_dev()` for each `i2sbus` or `i2s-modem` node. A candidate node must be named like `i2s-a` and must provide a supported `layout-id` or selected `device-id`, unless forced. The add path requests IRQs, claims memory regions, maps interface/TX/RX DBDMA registers, allocates both descriptor rings, registers with the control layer, registers the `soundbus_dev`, and enables cell, controller, and clock control.

Remove walks the control list and unregisters soundbus devices. Suspend notifies each codec, then waits for both streams to stop. Resume re-prepares bus PCM state and notifies codecs.

## Dependencies
- macio, Open Firmware node/resource/IRQ helpers, DMA coherent allocation, and PowerMac DBDMA definitions.
- `i2sbus_control_*()` from the I2S control layer.
- `soundbus_add_one()`, `soundbus_remove_one()`, and `soundbus_dev_put()` from the generic soundbus layer.
- PCM helpers and IRQ handlers from `pcm.c`.

## Integration Points
- Exposes each discovered bus as a `soundbus_dev` with `attach_codec` and `detach_codec` callbacks.
- The modalias set from `layout-id` or `device-id` drives codec/fabric matching through soundbus/sysfs.
- Uses macio driver registration for hardware discovery and PM callbacks.

## Risks
- Resource fixups depend on layout IDs `76` and `36`; unknown Apple device-tree variants may map registers incorrectly.
- `i2sbus_add_dev()` returns `0` for most failures, so probe sees unsupported nodes and failed allocation similarly.
- IRQs are requested before resources are fully mapped; cleanup correctness is important on partial failures.
- The `force` parameter can bind to hardware without a known fabric layout.

## Test/Build Signals
- Built when the AOA I2S soundbus driver is selected by Kbuild.
- Probe logs include resource claim failures and control-layer rejection.
- Runtime signals are successful `/sys` soundbus device registration, codec attachment, and TX/RX IRQ activity.
- PM testing should cover suspend while streams are stopping and resume with attached codecs.
