# Research: sources/linux/arch/sh/kernel/cpu/sh4a/setup-shx3.c

## Purpose
Board support file for SH-X3 prototype systems. It declares early serial and timer platform devices, defines the SH-X3 interrupt controller topology, and provides the platform memory and IRQ setup hooks consumed during arch bring-up.

## Important APIs/Data Structures
- Key functions: `shx3_devices_setup()`, `plat_early_device_setup()`, `plat_irq_setup_pins()`, `plat_irq_setup()`, `plat_mem_setup()`

## Control Flow
Static platform_device and resource tables are built first. arch_initcall(shx3_devices_setup) registers the device array for normal probe order, while plat_early_device_setup() exposes the same devices to the early-platform path. plat_irq_setup_pins() optionally muxes GPIO lines into IRQ mode, plat_irq_setup() registers the INTC descriptors, and plat_mem_setup() contributes SH-X3 specific memory zoning information during early boot.

## Dependencies
- Included headers indicate dependencies on `linux/platform_device.h`, `linux/init.h`, `linux/serial.h`, `linux/serial_sci.h`, `linux/io.h`, `linux/gpio.h`, `linux/sh_timer.h`, `linux/sh_intc.h`, `cpu/shx3.h`, `asm/mmzone.h`.
- Lifecycle hooks are wired through initcalls: `shx3_devices_setup`.

## Integration Points
Integrates with the platform bus via platform_add_devices(), with serial/timer drivers via sh-sci and sh-tmu names and resources, with GPIO muxing through gpio_request(), and with the SH interrupt core through DECLARE_INTC_DESC/DECLARE_INTC_DESC_ACK and register_intc_controller().

## Risks
The file hard-codes physical addresses and event vectors, so mistakes break very early boot or device interrupt delivery. The comment documenting the skipped SCIF instance shows one silicon quirk already encoded here; edits that ignore that overlap can reintroduce impossible interrupt routing.

## Test/Build Signals
- Build signals are the arch_initcall and successful compilation of the large static resource/INTC tables. Runtime signals are early console availability on the registered SCIF ports, timer interrupts on the TMUs, and correct external IRQ pin muxing on SH-X3 hardware.
- Observed initcall hooks in the source: `shx3_devices_setup`.
