# Research: sources/linux/drivers/platform/x86/intel/int0002_vgpio.c

## Purpose
This driver models the Bay Trail/Cherry Trail `INT0002` ACPI PME event as a virtual GPIO controller. It clears the PME bus 0 GPE status bit to avoid IRQ storms and lets ACPI GPIO event handling invoke firmware methods.

## Important APIs/Data Structures
`struct int0002_data` embeds a `gpio_chip`, stores the shared parent IRQ, and counts wake-enable requests. Constants define the virtual GPIO pin 2 and GPE0a status/enable I/O ports. `int0002_irqchip` supplies ack, mask, unmask, and wake callbacks.

## Control Flow
Probe restricts binding to Bay Trail or Cherry Trail, requests the shared parent IRQ directly, initializes a dummy GPIO chip with one valid interrupt pin, attaches the irqchip, registers the gpiochip, registers an ACPI wake handler, and enables wakeup. The IRQ handler checks the GPE status bit, dispatches the virtual GPIO IRQ through gpiolib, and signals a hard wakeup event. Suspend/resume only enable parent IRQ wake for s2idle-style paths when requested.

## Dependencies
The file depends on ACPI, gpiolib/irqchip, platform SoC detection, raw I/O port access, suspend mode helpers, and wakeup handler registration.

## Integration Points
ACPI `_AEI` and `_L02`/`_E02` handlers can be driven through gpiolib as if this were a real GPIO controller. It binds the ACPI ID `INT0002`.

## Risks
This is intentionally a firmware compatibility shim, not real GPIO hardware. The shared IRQ cannot be handled as a normal chained gpiochip IRQ. Direct port access to fixed GPE0a registers is platform-specific. Wake accounting increments/decrements without explicit underflow guarding.

## Test/Build Signals
Build requires `CONFIG_INTEL_INT0002_VGPIO`, GPIOLIB, ACPI, and PM_SLEEP. Runtime signals include no IRQ storm on IRQ 9 after PME, ACPI event handlers firing, and correct wake behavior on Bay Trail/Cherry Trail only.
