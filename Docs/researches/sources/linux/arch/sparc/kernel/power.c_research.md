# Research: sources/linux/arch/sparc/kernel/power.c

## Purpose
Implements a minimal platform power-button driver. It maps a control register, detects whether the OF node represents a button-backed power device, and requests an IRQ that triggers orderly system poweroff.

## Important APIs/data structures
- Global `power_reg`: mapped control register base, though the file currently does not actively use it after mapping.
- `power_handler()`: IRQ handler that calls `orderly_poweroff(true)`.
- `has_button_interrupt()`: filters interrupts based on sentinel IRQ value and OF `button` property.
- `power_probe()`: maps the register, logs the address, and conditionally requests the power-button IRQ.
- `power_driver` and `power_match`: builtin platform driver glue.

## Control flow
- The builtin platform driver probes OF nodes named `power`.
- `power_probe()` maps 4 bytes of register space, logs the control-register address, checks whether the node advertises a button interrupt, and if so registers `power_handler()`.
- On interrupt, `power_handler()` asks userspace/kernel policy to perform an orderly shutdown.

## Dependencies
- Platform driver and OF APIs, reboot/poweroff infrastructure, IRQ subsystem, SPARC OF ioremap support.

## Integration points
- `builtin_platform_driver(power_driver)` ensures the driver is always present in built kernels.
- Connects firmware-described power-button hardware to the generic Linux orderly-poweroff path.

## Risks
- The mapped register is unused, so status/ack handling is incomplete; the file even notes a `FIXME`.
- If `request_irq()` fails, the system silently loses power-button handling beyond a printk.
- The IRQ validity heuristic is simple and firmware-dependent.

## Test/build signals
- Probe logs the OF node name and control-register physical address.
- Runtime validation is pressing the hardware power button and observing `orderly_poweroff()` execution.
