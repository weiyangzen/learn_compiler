# Research: sources/linux/arch/powerpc/include/asm/ps3.h

## Purpose
Defines the main PS3 platform contract for firmware versioning, OS-area access, DMA/MMIO mapping, interrupt setup, LV1 result handling, system-bus device registration, system-manager callbacks, and PS3 logical performance monitor services.

## Important APIs/data structures
Important pieces include `union ps3_firmware_version`, `struct ps3_os_area_flash_ops`, `struct ps3_dma_region` and `struct ps3_dma_region_ops`, `struct ps3_mmio_region` and `struct ps3_mmio_region_ops`, `enum lv1_result`, `struct ps3_system_bus_device`, `struct ps3_system_bus_driver`, `struct ps3_sys_manager_ops`, and the many DMA/MMIO/IRQ/LPM helper functions. The header also exposes PS3-specific PMU accessors and early-memory initialization hooks.

## Control flow
A PS3 driver typically initializes DMA or MMIO region state, registers a `ps3_system_bus_device`, opens the underlying hypervisor device, sets up event or I/O interrupts, and then uses the mapped resources for I/O. System-management users register restart and power-off callbacks, while LPM clients open the monitor, control counters or trace buffers, copy data out, and close it again.

## Dependencies
The interface depends on Linux device and type infrastructure, Cell PMU definitions, and out-of-line LV1 hypervisor call implementations. Many declarations also assume standard kernel synchronization and list primitives supplied by included headers or by includers.

## Integration points
This header is the shared contract for essentially all PS3 platform drivers: storage, GPU, AV settings, networking, USB, sound, system management, and performance monitoring. It also bridges Linux driver model objects (`struct device`, `struct device_driver`) to PS3-specific system-bus semantics.

## Risks
The interface spans resource mapping, interrupts, hypervisor result decoding, and driver lifecycle management, so lifetime and sequencing mistakes can leave devices open, IRQs orphaned, or DMA windows inconsistent. The many subsystem-specific enums and result codes also make it easy for callers to pass structurally correct but semantically wrong values.

## Test/build signals
Build confidence comes from `CONFIG_PS3` kernels and PS3 subsystem drivers compiling against these shared types. Runtime validation requires successful system-bus enumeration, LV1 device open/close behavior, correct IRQ delivery, working DMA/MMIO mappings, and reliable power-management and PMU operations on PS3 hardware.
