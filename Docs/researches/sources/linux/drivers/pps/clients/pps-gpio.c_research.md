# Research: sources/linux/drivers/pps/clients/pps-gpio.c

## Purpose
This platform driver exposes a GPIO interrupt as a PPS source. It can capture assert edges, optionally capture clear edges, and optionally drive an echo GPIO for a configured active duration.

## Important APIs/Data Structures
The private state is `struct pps_gpio_device_data`, containing IRQ, PPS device, `pps_source_info`, GPIO descriptors, echo timer, edge settings, and echo timing. Key functions are `pps_gpio_setup()`, `pps_gpio_irq_handler()`, `pps_gpio_echo()`, `pps_gpio_probe()`, and `pps_gpio_remove()`.

## Control Flow
Probe allocates state, gets the input GPIO, reads `assert-falling-edge`, optionally gets an `echo` GPIO and `echo-active-ms`, maps the GPIO to an IRQ, fills PPS capabilities, registers the PPS source, and requests the IRQ. The IRQ handler timestamps first with `pps_get_ts()`, reads the GPIO level when needed, classifies assert/clear edge, and calls `pps_event()`. Remove frees IRQ, unregisters PPS, deletes the echo timer, and drives echo inactive.

## Dependencies
The file depends on platform devices, firmware/device properties, GPIO descriptor APIs, interrupts, timers, jiffies, and `linux/pps_kernel.h`.

## Integration Points
It matches device tree compatible `pps-gpio`, registers with the PPS core, and exposes the PPS source through `/dev/ppsN` and PPS sysfs.

## Risks
`capture_clear` exists in state but is not populated in this file, so clear capture depends on external initialization that is not visible here. Echo configuration rejects missing or out-of-range `echo-active-ms`. IRQ edge flags must match wiring, or events will be inverted or missed.

## Test/Build Signals
Build requires `CONFIG_PPS_CLIENT_GPIO`. Runtime signals include successful IRQ request, a registered PPS source named from the platform device, and PPS events arriving on GPIO transitions.
