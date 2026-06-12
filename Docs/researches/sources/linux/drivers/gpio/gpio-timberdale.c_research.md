# Research: sources/linux/drivers/gpio/gpio-timberdale.c

## Purpose
This built-in platform driver exposes GPIOs from the Timberdale FPGA and optionally maps FPGA GPIO interrupts onto fixed child IRQ numbers supplied through platform data.

## Important APIs/Data Structures
`struct timbgpio` stores MMIO base, spinlock, gpiochip, IRQ base, and cached interrupt-enable state. `struct timbgpio_platform_data` from `linux/timb_gpio.h` supplies GPIO base, IRQ base, and pin count.

## Control Flow
GPIO direction and set operations call `timbgpio_update_bit()` to read-modify-write data or direction registers under a spinlock. Probe validates platform data, maps MMIO, fills the gpiochip, registers it, disables interrupts, and if a parent IRQ plus valid IRQ base exist, installs per-line IRQ chips and a chained parent handler. The chained handler acknowledges the parent, reads pending bits, clears them, temporarily clears IER to work around simultaneous interrupt corruption, dispatches child IRQs, and restores the cached IER.

## Dependencies
It depends on legacy platform data, MMIO, gpiolib, fixed IRQ descriptor APIs, chained IRQ handling, and an FPGA register ABI.

## Integration Points
The driver name is `timb-gpio` and uses `builtin_platform_driver()`, so it is not a loadable module. GPIO consumers may call `.to_irq` only when the IRQ base is valid.

## Risks
It uses fixed IRQ base arithmetic rather than irqdomain allocation, making integration sensitive to platform IRQ numbering. Both-edge support requires hardware version greater than 2. Direction semantics are hardware-specific: setting the direction bit means input. Output direction ignores the requested initial value.

## Test/Build Signals
Build requires Timberdale platform data definitions. Runtime tests should cover no-IRQ and IRQ-enabled variants, FPGA version 2 versus version 3 trigger capabilities, simultaneous interrupts, and direction/value behavior across all configured pins.
