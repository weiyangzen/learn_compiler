# Research: sources/linux/drivers/gpio/gpio-winbond.c

## Purpose

This file exposes GPIO ports on Winbond/Nuvoton Super I/O chips, currently targeting W83627UHG-compatible hardware. It probes legacy Super I/O configuration ports, enables selected GPIO logical devices based on module parameters, handles pin-function conflicts, and registers one sleepable gpio chip whose line count depends on the enabled ports.

## Important APIs/Data Structures

`struct winbond_gpio_params` stores module parameters: base port, enabled GPIO ports, push-pull/open-drain masks, and overrides for special GPIO2 pins. `struct winbond_gpio_info` describes each GPIO port's logical device, enable bit, output mode bit, direction register, inversion register, data register, and conflict metadata. Low-level Super I/O helpers enter and leave extended function mode, select logical devices, and read/write indexed registers. The gpiolib callbacks are `winbond_gpio_get`, `winbond_gpio_direction_in`, `winbond_gpio_direction_out`, and `winbond_gpio_set`.

## Control Flow

The ISA match path validates module parameters, probes either the specified base or the two default Super I/O bases, and checks the chip ID. Probe enters extended mode, configures all requested ports, clears ports disabled by fatal conflicts, computes the gpio count, attaches the device as parent, and registers the chip. GPIO operations translate the flat offset into a selected port and bit, enter extended mode, select the logical device, account for inversion, update direction or data, then leave extended mode.

## Dependencies

The driver depends on ISA driver registration, legacy port I/O, muxed I/O region reservation, gpiolib, module parameters, and bit operations. It uses only Super I/O indexed configuration registers for hardware access and marks callbacks `can_sleep` because `request_muxed_region` can block.

## Integration Points

It registers through `module_isa_driver` with one possible device instance. Integration is almost entirely parameter-driven: `base`, `gpios`, `ppgpios`, `odgpios`, `pledgpio`, and `beepgpio` control probing and port behavior. Firmware conflict handling protects UART, FDC, power LED, BEEP, and I2C-shared pins unless explicitly allowed or configured as warning-only.

## Risks

The driver can reconfigure firmware-owned Super I/O pins, so conservative parameter handling is important. GPIO2 special pins are blocked by default because they may drive basic PC functions. Incorrect `gpios`, `ppgpios`, or `odgpios` masks can disable all ports or request conflicting output modes. All hardware access depends on correctly entering and leaving extended function mode around each operation.

## Test/Build Signals

Build signals are `module_isa_driver(winbond_gpio_idriver, 1)`, module parameter declarations, and `MODULE_DESCRIPTION("GPIO interface for Winbond Super I/O chips")`. Runtime signals include chip ID logging, rejection of unknown or conflicting parameter masks, warnings for shared active functions, computed gpio count including the five-pin GPIO6 adjustment, and normal get/set/direction behavior on enabled ports.
