# Research: sources/linux/include/linux/mtd/hyperbus.h

## Purpose
Defines the HyperBus controller/device abstraction used to expose HyperFlash or HyperRAM devices through the MTD map layer.

## Important APIs/data structures
`enum hyperbus_memtype` distinguishes HyperFlash and HyperRAM. `struct hyperbus_device` embeds `struct map_info` plus device-tree node, MTD pointer, controller pointer, memory type, and private data. `struct hyperbus_ops` supplies 16-bit register/data operations, bulk copy operations, and optional calibration. `struct hyperbus_ctlr` holds the controller device, calibration state, and ops. Registration APIs are `hyperbus_register_device()` and `hyperbus_unregister_device()`.

Local declaration scan: 10 macros, 8 struct declarations, 2 enum declarations. Notable declarations include structs `hyperbus_device`, `map_info`, `device_node`, `mtd_info`, `hyperbus_ctlr`, `hyperbus_ops`; enums `hyperbus_memtype`, `hyperbus_memtype`.

## Control flow
A controller fills `hyperbus_ctlr.ops`, creates a `hyperbus_device`, calibrates if needed, registers it, and the core uses the supplied operations to back map reads/writes and MTD probing. Unregister tears down the MTD/device binding.

## Dependencies
Includes `linux/mtd/map.h` and relies on `struct device`, `struct device_node`, and `struct mtd_info` declarations available in kernel builds. Direct include scan: `<linux/mtd/map.h>`.

## Integration points
Connects HyperBus controller drivers to map-based flash probing and MTD registration, especially for HyperFlash devices that behave like memory-mapped NOR behind a HyperBus controller.

## Risks
HyperBus command/address-space bits must be encoded correctly for register versus memory access. Calibration is controller-specific and a stale `calibrated` state can produce intermittent data corruption.

## Test/build signals
Builds of HyperBus controller drivers and map/MTD support are compile signals. Runtime signals include successful calibration, ID/CFI reads through `read16`, and reliable MTD reads/writes through copy ops.
