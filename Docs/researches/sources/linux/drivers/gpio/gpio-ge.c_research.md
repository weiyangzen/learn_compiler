# Research: sources/linux/drivers/gpio/gpio-ge.c

## Purpose
GE FPGA-based GPIO driver for several GE boards, exposing big-endian MMIO GPIO registers through generic GPIO helpers.

## Important APIs and Data Structures
Uses one `gpio_generic_chip` per platform device. OF match data supplies the number of GPIOs for each board compatible. Register macros define direction, input, output, trigger, polarity, interrupt status, overrun, and mode registers, though only GPIO data/direction/output are used.

## Control Flow
Probe allocates a generic chip, maps the MMIO resource, initializes it with input, output, direction-input register, and big-endian byte-order flag, builds a label from the fwnode, applies `ngpio` from match data, and registers the chip. The platform driver uses `module_platform_driver_probe()`, so probe is discarded after init-style probing.

## Dependencies
Depends on OF match data, platform MMIO, GPIO generic, and big-endian generic register access support.

## Integration Points
Compatibles are `gef,sbc610-gpio`, `gef,sbc310-gpio`, and `ge,imp3a-gpio`, with respective line counts encoded in match data.

## Risks
The TODO notes output modes and interrupts are not configured. IRQ-related hardware registers are ignored. Direction uses `dirin`, so hardware direction polarity must match the generic helper assumption. No custom locking beyond generic-chip behavior is present.

## Test and Build Signals
Build requires GPIO generic and OF. Runtime checks should verify board-specific `ngpio`, big-endian register access, direction and output behavior, and successful fwnode-based labeling.
