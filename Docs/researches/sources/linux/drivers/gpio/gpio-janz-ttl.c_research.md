# Research: sources/linux/drivers/gpio/gpio-janz-ttl.c

## Purpose
This driver exposes the Janz MODULbus VMOD-TTL module as a 20-line output GPIO device. It initializes the TTL hardware into open-drain, output-enabled mode and uses shadow registers to track output state.

## Important APIs/Data Structures
`struct ttl_control_regs` describes the big-endian register layout for ports A, B, C, and control. `struct ttl_module` contains the gpiochip, MMIO register pointer, per-port shadow bytes, and a spinlock. Core callbacks are `ttl_get_value`, `ttl_set_value`, and `ttl_setup_device`.

## Control Flow
Probe requires `janz_platform_data`, maps the module registers, resets/configures the device, initializes the gpiochip with get/set methods, assigns 20 GPIOs and dynamic base, and registers it. Set operations choose the target port from the GPIO offset, update the relevant shadow byte under lock, and write the full port value.

## Dependencies
It depends on `linux/mfd/janz.h`, platform data, platform MMIO resources, big-endian 16-bit I/O accessors, spinlocks, and gpiolib.

## Integration Points
The platform driver name and alias are `janz-ttl`, making it a child of the Janz MFD/platform setup. Gpiolib sees output-only behavior because no direction callbacks are provided.

## Risks
The driver returns cached output values rather than reading hardware state. It configures all ports as outputs and open-drain during probe, which can disturb external circuitry if the board expects another reset state. Probe fails without platform data.

## Test/Build Signals
Build signals include the platform driver and MFD header dependency. Runtime checks should verify reset/config sequence, big-endian register writes, all three port offset ranges, shadow consistency, and gpiochip registration with exactly 20 lines.
