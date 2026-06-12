# Research: sources/linux/arch/sh/boards/mach-x3proto/setup.c

## Purpose
Prototype-board support for the SH-X3 baseboard at `sources/linux/arch/sh/boards/mach-x3proto/setup.c`. The file deals with baseboard GPIO, interrupt selection, or platform registration.

## Important APIs/Data Structures
- Functions or entry points: `x3proto_init_irq`, `x3proto_devices_setup`, `x3proto_setup`.
- Data structures: `resource`, `platform_device`, `smc91x_platdata`, `r8a66597_platdata`, `m66592_platdata`, `gpio_keys_button`, `gpio_keys_platform_data`, `sh_machine_vector`.

## Control Flow
Initialization is anchored by initcall hooks such as `x3proto_devices_setup`. Within the file, the main callable steps revolve around `x3proto_init_irq`, `x3proto_devices_setup`, `x3proto_setup`, with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/platform_device.h>`, `<linux/kernel.h>`, `<linux/io.h>`, `<linux/smc91x.h>`, `<linux/irq.h>`, `<linux/interrupt.h>`, `<linux/input.h>`, ....
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `DMA subsystem types`, `GPIO and irqdomain helpers`, `platform-device registration`.

## Integration Points
- Couples the SH-X3 prototype board files: GPIO handling depends on interrupt-level selection and board setup to expose usable devices.
- Call-level integration is visible through symbols such as `x3proto_init_irq`, `x3proto_devices_setup`, `x3proto_setup`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.

## Test/Build Signals
- Initcall presence (`x3proto_devices_setup`) means boot logs and successful subsystem registration are the first runtime checks.
