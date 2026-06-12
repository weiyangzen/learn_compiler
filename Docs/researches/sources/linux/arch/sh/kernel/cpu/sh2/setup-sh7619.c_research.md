# Research: sources/linux/arch/sh/kernel/cpu/sh2/setup-sh7619.c

## Purpose
Describes SH7619 interrupt vectors and platform devices, then registers the early and normal device sets used during board bring-up.

## Important APIs/Data Structures
- Function `sh7619_devices_setup()`.
- Function `plat_irq_setup()`.
- Function `plat_early_device_setup()`.
- Init hook `arch_initcall(sh7619_devices_setup);`.
- Key local object `static struct intc_vect vectors[] __initdata = {`.
- Key local object `static struct intc_prio_reg prio_registers[] __initdata = {`.
- Key local object `static struct plat_sci_port scif0_platform_data = {`.

## Control Flow
Static tables describe vectors, priorities, and resources. Early boot enables a timer clock and registers a reduced early-device set; later `arch_initcall()` registers the full platform-device array and `plat_irq_setup()` installs the interrupt controller.

## Dependencies
- Includes <linux/platform_device.h>
- Includes <linux/init.h>
- Includes <linux/serial.h>
- Includes <linux/serial_sci.h>
- Includes <linux/sh_eth.h>
- Includes <linux/sh_timer.h>
- Includes <linux/io.h>
- Includes <asm/platform_early.h>

## Integration Points
- Hooks into boot with `arch_initcall(sh7619_devices_setup);`.
- Connects board resources to platform devices and interrupt controllers.

## Risks
This code operates close to SH hardware and boot sequencing, so incorrect register values or ordering bugs tend to fail early and non-locally.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Runtime signal is the expected boot-time registration of the declared devices or controllers.
