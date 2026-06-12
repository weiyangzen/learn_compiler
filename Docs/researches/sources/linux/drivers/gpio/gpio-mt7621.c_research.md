# Research: sources/linux/drivers/gpio/gpio-mt7621.c

## Purpose
This built-in platform driver supports the MediaTek MT7621 GPIO controller. It exposes three 32-line banks, each as a separate generic MMIO gpiochip, and handles shared-bank interrupts.

## Important APIs/Data Structures
`struct mtk` stores the device, MMIO base, shared parent IRQ, and three `struct mtk_gc` bank objects. `struct mtk_gc` embeds an irqchip, a generic GPIO chip, bank index, and cached rising/falling/high/low interrupt trigger masks. Register constants define per-bank data, set/clear, direction, polarity, edge/level enable, status, and edge registers.

## Control Flow
`mediatek_gpio_probe()` maps the controller, obtains the parent IRQ, stores driver data, and probes three banks. `mediatek_gpio_bank_probe()` initializes generic GPIO accessors for one bank, assigns OF xlate logic, labels and offsets the chip, optionally requests the shared parent IRQ for that bank, configures a gpiolib irqchip, registers the gpiochip, and clears polarity. The shared handler reads bank status, dispatches each pending child IRQ, and acknowledges by writing the status bit. IRQ type updates cached masks; unmask copies the selected cached trigger bits into hardware enable registers; mask clears all trigger enables for that pin.

## Dependencies
The driver depends on OF compatible `mediatek,mt7621-gpio`, platform MMIO resources, one platform IRQ, gpiolib generic MMIO, and IRQ support. It is registered with `builtin_platform_driver()`.

## Integration Points
Each bank's `of_xlate` accepts a global GPIO number and rejects it if it does not belong to that bank, then returns the bank-local offset. All banks request the same parent IRQ with `IRQF_SHARED`, using the bank gpiochip as handler data.

## Risks
`mediatek_gpio_irq_type()` lacks a default error return for invalid trigger types, so unsupported types leave all masks clear while returning success. Parent IRQ is mandatory; probe fails if no IRQ is supplied, even if a board only needs GPIO without interrupts. The cached trigger masks are not protected by a lock in `irq_type`, though mask/unmask hardware writes use the generic chip lock. Three shared IRQ registrations require correct status filtering per bank.

## Test/Build Signals
Build with MT7621 platform, GPIO_GENERIC, and IRQ support. Runtime validation includes three registered 32-line chips, correct OF translation for global GPIO specifiers, set/clear/direction operations, shared IRQ dispatch per bank, and trigger programming for rising, falling, both, high, and low modes.
