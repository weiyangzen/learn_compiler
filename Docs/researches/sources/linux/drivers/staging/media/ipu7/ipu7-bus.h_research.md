# Research: sources/linux/drivers/staging/media/ipu7/ipu7-bus.h

## Purpose
Defines the IPU7 auxiliary bus-device representation and subsystem-driver metadata.

## Important APIs/Data Structures
`enum ipu7_subsys` identifies IS and PS subsystems. `struct ipu7_bus_device` wraps `auxiliary_device`, auxiliary driver metadata, device list node, subsystem id, platform data, MMU, parent IPU device, buttress control, DMA mask, firmware scatterlist/entry point, syscom context, and boot config DMA state. `struct ipu7_auxdrv_data` provides ISR callbacks and a threaded-IRQ wake flag.

## Control Flow
The header provides container conversion macros and declarations for initialize/add/delete operations; implementation lives in `ipu7-bus.c`.

## Dependencies
Includes auxiliary bus, device, irqreturn, list, scatterlist, boot ABI, and syscom headers.

## Integration Points
Core IPU code creates these devices, buttress IRQ dispatch calls their ISR callbacks, DMA/boot/syscom code stores subsystem state here, and auxiliary drivers retrieve private data through `ipu7_bus_get_drvdata()`.

## Risks
The structure aggregates ownership from many layers; lifetime must be controlled by auxiliary device release and `ipu7_bus_del_devices()`. ISR callback pointers must be valid when buttress interrupts are enabled.

## Test/Build Signals
Compile-time validation comes from modules using the conversion macros and fields. Runtime signals are correct auxiliary probe/remove, IRQ dispatch to ISYS/PSYS, and PM/firmware state remaining attached to the right subsystem.
