# Research: sources/linux/arch/sh/kernel/cpu/sh2a/setup-mxg.c

## Purpose
Registers MX-G interrupt topology and early platform devices for serial and timer support.

## Important APIs/Data Structures
- Function `mxg_devices_setup()`.
- Function `plat_irq_setup()`.
- Function `plat_early_device_setup()`.
- Init hook `arch_initcall(mxg_devices_setup);`.
- Key local object `static struct intc_vect vectors[] __initdata = {`.
- Key local object `static struct intc_group groups[] __initdata = {`.
- Key local object `static struct intc_prio_reg prio_registers[] __initdata = {`.

## Control Flow
The file declares interrupt vectors, grouping, mask/priority tables, and platform resources. Boot uses the early-device helper first, then the normal initcall path adds the full device array and the IRQ setup path registers the controller.

## Dependencies
- Includes <linux/platform_device.h>
- Includes <linux/init.h>
- Includes <linux/serial.h>
- Includes <linux/serial_sci.h>
- Includes <linux/sh_timer.h>
- Includes <asm/platform_early.h>
- Depends on the Linux initcall and platform-device infrastructure.

## Integration Points
- Hooks into boot with `arch_initcall(mxg_devices_setup);`.
- Connects board resources to platform devices and interrupt controllers.

## Risks
This code operates close to SH hardware and boot sequencing, so incorrect register values or ordering bugs tend to fail early and non-locally.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Runtime signal is the expected boot-time registration of the declared devices or controllers.
