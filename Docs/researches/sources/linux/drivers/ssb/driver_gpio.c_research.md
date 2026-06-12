# Research: sources/linux/drivers/ssb/driver_gpio.c

## Purpose
This file adapts SSB ChipCommon or EXTIF GPIO registers to the Linux GPIO subsystem and, on embedded systems, creates IRQ domains for GPIO interrupts.

## Important APIs/Data Structures
The file fills `struct gpio_chip` callbacks for get, set, direction input/output, request/free, and optional `to_irq`. It defines ChipCommon and EXTIF `struct irq_chip` instances and IRQ handlers under `CONFIG_SSB_EMBEDDED`. Public SSB entry points are `ssb_gpio_init()` and `ssb_gpio_unregister()`.

## Control Flow
`ssb_gpio_init()` prefers ChipCommon GPIO when available and falls back to EXTIF GPIO. ChipCommon setup registers a 16-pin gpiochip, applies request/free pull behavior, and may create a linear IRQ domain backed by the ChipCommon GPIO interrupt. EXTIF setup registers a 5-pin gpiochip and may create a similar IRQ domain. IRQ handlers compute active pins from input, mask, and polarity registers, dispatch mapped GPIO IRQs, then update polarity for edge-style emulation.

## Dependencies
The file depends on GPIOLIB, IRQ core APIs, irqdomain support for embedded builds, SSB ChipCommon/EXTIF GPIO helpers, and MIPS IRQ numbering via `ssb_mips_irq()`.

## Integration Points
`main.c` calls `ssb_gpio_init()` when queued buses are attached and `ssb_gpio_unregister()` during bus removal. `embedded.c` provides bus-level GPIO exports that use the same underlying ChipCommon or EXTIF registers. GPIO consumers see a normal Linux gpiochip.

## Risks
Only one GPIO provider is registered per bus, with ChipCommon taking priority over EXTIF. IRQ polarity is toggled based on current input level, so missed state changes can affect interrupt behavior. Embedded IRQ setup assumes native SSB bus type and hardcoded MIPS IRQ offsets. ChipCommon has pull-up/pull-down request behavior while EXTIF does not.

## Test/Build Signals
Build with `CONFIG_SSB_DRIVER_GPIO` and `CONFIG_GPIOLIB`; embedded IRQ paths need `CONFIG_SSB_EMBEDDED`. Runtime checks include gpiochip registration/removal, ChipCommon 16-pin and EXTIF 5-pin behavior, input/output direction changes, pull handling, GPIO-to-IRQ mappings, shared IRQ handling, and cleanup of irqdomain mappings.
