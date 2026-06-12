# Research: sources/linux/arch/powerpc/platforms/85xx/sgy_cts1000.c

## Purpose
`sources/linux/arch/powerpc/platforms/85xx/sgy_cts1000.c` is a standalone platform driver rather than a machine descriptor. It binds to a GPIO-backed halt signal on Servergy CTS-1000 systems and converts that signal into orderly kernel power-off behavior using a workqueue and an interrupt handler.

## Important APIs/Data Structures
Key entry points are `gpio_halt_wfn`, `gpio_halt_cb`, `gpio_halt_irq`, `__gpio_halt_probe`, `gpio_halt_probe`, `gpio_halt_remove`. Important local data structures include `gpio_desc`, `of_device_id`, `work_struct`, `platform_device`, `device_node`, `platform_driver`. Prominent macros/constants are `pr_fmt`. Direct header coupling is visible through includes such as `linux/err.h`, `linux/platform_device.h`, `linux/device.h`, `linux/gpio/consumer.h`, `linux/module.h`, `linux/of_irq.h`, `linux/workqueue.h`, `linux/reboot.h`, ....

## Control Flow
The module entry path is the `platform_driver` registered by `module_platform_driver(gpio_halt_driver)`. Probe resolves the child GPIO and IRQ resources, the interrupt handler schedules a work item, and that work item invokes the machine power-off path rather than stopping the system directly in interrupt context.

## Dependencies
Compile-time dependencies include `linux/err.h`, `linux/platform_device.h`, `linux/device.h`, `linux/gpio/consumer.h`, `linux/module.h`, `linux/of_irq.h`, `linux/workqueue.h`, `linux/reboot.h`, `linux/interrupt.h`, `asm/machdep.h`. Device-tree bindings or compatible strings referenced directly include `sgy,gpio-halt`, `fsl,qoriq-gpio`.

## Integration Points
Integration points are the OF platform bus, GPIO consumer API, IRQ core, and the architecture halt/poweroff callbacks reached through `orderly_poweroff()`.

## Risks
The driver reacts to a GPIO-triggered halt condition, so incorrect polarity, IRQ wiring, or child-node matching can cause missed shutdown events or spurious poweroff. Because it touches system poweroff behavior, false positives are especially disruptive.

## Test/Build Signals
Runtime presence is signaled by registrations such as `module_platform_driver(gpio_halt_driver)`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
