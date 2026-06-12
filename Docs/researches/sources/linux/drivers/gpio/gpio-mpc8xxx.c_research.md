# Research: sources/linux/drivers/gpio/gpio-mpc8xxx.c

## Purpose
This platform driver supports GPIO controllers on MPC512x, MPC8349, MPC8572, MPC8610, QorIQ, Layerscape, and compatible NXP/Freescale SoCs. It provides 32-line MMIO GPIO operation, SoC-specific quirks, interrupt domains, and wakeup support.

## Important APIs/Data Structures
`struct mpc8xxx_gpio_chip` embeds `struct gpio_generic_chip`, the mapped register base, a raw spinlock, a saved generic direction-output callback, an IRQ domain, and parent IRQ number. `struct mpc8xxx_gpio_devtype` holds optional per-compatible overrides for direction output, get, and IRQ type programming. `mpc_pin2mask()` converts GPIO offsets to the big-endian hardware bit assignment.

## Control Flow
`mpc8xxx_probe()` allocates state, maps registers, initializes a generic GPIO chip using `GPIO_DAT` and `GPIO_DIR`, applies endian flags, stores original direction output, applies compatible-specific overrides, enables input buffers for QorIQ/LS/ACPI variants, registers the gpiochip, creates a linear IRQ domain if a parent IRQ is present, masks and acks all interrupts, requests the parent cascade IRQ, and initializes wakeup. The cascade handler combines `GPIO_IER` and `GPIO_IMR`, then dispatches child IRQs with reversed bit numbering. IRQ callbacks mask/unmask `GPIO_IMR`, ack `GPIO_IER`, and program trigger polarity in `GPIO_ICR`/`GPIO_ICR2`.

## Dependencies
The driver depends on platform MMIO resources, OF and optional ACPI matching, gpiolib generic MMIO, IRQ domains, generic PM wake support, and endian-aware register access through the generic helper. It registers at `arch_initcall()`.

## Integration Points
OF compatibles select quirks for MPC5121 input-only GPIOs 28-31, MPC5125 input-only GPIOs 0-3, MPC8572 output readback erratum, and MPC512x two-bit interrupt type registers. ACPI ID `NXP0031` is supported. `to_irq` creates child mappings from the driver's IRQ domain.

## Risks
`mpc8xxx_irq_chip.irq_set_type` is global and overwritten based on detected devtype, relying on the assumption that only one controller type exists on a machine. If no IRQ domain can be created, probe continues after gpiochip registration without IRQ support. Big-endian bit numbering means all interrupt and GPIO masks must use `mpc_pin2mask()`. The remove path calls `irq_set_chained_handler_and_data()` even though the parent IRQ was requested with `devm_request_irq()`, which is unusual but guarded by domain presence.

## Test/Build Signals
Build with GPIO_GENERIC, IRQ domains, OF or ACPI, and the target SoC support. Runtime checks include GPIO registration, correct endian and bit mapping, SoC-specific input-only restrictions, working cascade IRQs for supported trigger types, wakeup enable/disable during suspend, and MPC8572 output readback from shadow state.
