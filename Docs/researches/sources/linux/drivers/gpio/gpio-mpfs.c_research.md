# Research: sources/linux/drivers/gpio/gpio-mpfs.c

## Purpose
This built-in platform driver supports Microchip PolarFire SoC GPIO and CoreGPIO RTL v3 controllers. It exposes up to 32 GPIOs through regmap-backed MMIO and supports optional per-line interrupts.

## Important APIs/Data Structures
`struct mpfs_gpio_chip` stores the regmap, compatible-specific input/output register offsets, and gpiochip. `struct mpfs_gpio_reg_offsets` distinguishes MPFS and CoreGPIO data register layouts. `mpfs_gpio_irqchip` provides immutable irqchip callbacks for type, mask, and unmask.

## Control Flow
`mpfs_gpio_probe()` allocates state, gets match data, maps MMIO, creates a raw-spinlock regmap, enables the clock, reads optional `ngpios` capped to 32, configures GPIO callbacks, counts OF IRQs, optionally fills gpiolib parent IRQ data, and registers the chip. Direction input writes the per-line control register to input mode; direction output enables output plus output buffer and writes the output bit. `get` reads either output or input register based on direction. The chained IRQ handler reads the IRQ status register, writes each pending bit back to clear it, and dispatches child IRQs.

## Dependencies
The driver depends on OF platform matching, clocks, regmap MMIO, gpiolib, and optional OF IRQ descriptions. Compatibles are `microchip,mpfs-gpio` and `microchip,coregpio-rtl-v3`.

## Integration Points
Firmware controls GPIO count via `ngpios` and interrupt availability through the number of IRQ resources. Parent IRQ handling is delegated to gpiolib using `parent_handler = mpfs_gpio_irq_handler`, with one parent entry per OF IRQ. The driver is registered with `builtin_platform_driver()`.

## Risks
`mpfs_gpio_irq_set_type()` lacks a default error path for unsupported types, leaving `interrupt_type` undefined if a caller passes an invalid trigger. `mpfs_gpio_set()` performs two unused `mpfs_gpio_get()` calls around the update, which may be leftover debug or ordering behavior. The interrupt handler always scans 32 bits even if `ngpios` is smaller. Direction/output operations ignore regmap update return codes in some paths.

## Test/Build Signals
Build with Microchip platform support, regmap, clock, and gpiolib. Runtime validation includes clock enable, GPIO count capping, MPFS versus CoreGPIO offset selection, direction/value operations, optional parent IRQ mapping, and interrupt trigger tests for edge and level modes.
