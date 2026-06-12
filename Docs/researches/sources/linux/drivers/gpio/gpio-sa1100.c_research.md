# Research: sources/linux/drivers/gpio/gpio-sa1100.c

## Purpose
`gpio-sa1100.c` provides legacy ARM SA-1100 GPIO support, including direct GPIO operations, GPIO-to-IRQ mapping, edge interrupt control, chained handlers for grouped GPIO IRQs, and syscore suspend/resume behavior.

## Important APIs/data structures
`struct sa1100_gpio_chip` wraps a `gpio_chip`, MMIO base, IRQ base, and cached masks for enabled, rising, falling, and wake-capable GPIO interrupts. The file uses a static global `sa1100_gpio_chip` with GPIO base 0 and `GPIO_MAX + 1` lines. The IRQ domain is created through `irq_domain_create_simple()`, and `sa1100_gpio_irq_chip` provides ack, mask, unmask, set_type, and set_wake callbacks.

## Control flow
`sa1100_init_gpio()` clears edge-detect state, registers the gpiochip, creates a 28-line IRQ domain starting at `IRQ_GPIO0`, and installs chained handlers for GPIO0-10 and GPIO11-27 parent IRQs. GPIO set writes dedicated set/clear registers; direction changes use local IRQ disable around GPDR read-modify-write. IRQ type updates cached rising/falling masks and rewrites GRER/GFER through `sa1100_update_edge_regs()`. The chained handler reads GEDR, clears active sources, and calls `generic_handle_irq()` for each set bit until no pending bits remain. Syscore suspend restricts wake edges to `irqwake`, clears pending interrupts, and resume restores normal edge registers.

## Dependencies
The driver depends on SA-1100 architecture headers, static hardware symbols, mach IRQ numbers, gpiolib, irqdomain, syscore operations, and SA11x0 wake support.

## Integration points
This is not a platform driver; it is initialized by the architecture via `sa1100_init_gpio()` and a `device_initcall()` registers syscore PM hooks. GPIO numbers and IRQ bases are legacy fixed values. Wake integration delegates to `sa11x0_gpio_set_wake()`.

## Risks
The file assumes SA-1100 global register symbols and fixed IRQ numbering. Direction updates use local IRQ masking rather than a spinlock, reflecting single-SoC legacy assumptions. Only edge-triggered GPIO IRQs are supported. Wake and non-wake edge masks share cached state and must be restored carefully across suspend.

## Test/build signals
Build signals require SA-1100 architecture support and related mach headers. Runtime validation includes fixed GPIO numbering, set/clear register behavior, direction changes, GPIO-to-IRQ translation, edge rising/falling/both interrupts across both parent ranges, wake enable/disable, and syscore suspend/resume edge restoration.
