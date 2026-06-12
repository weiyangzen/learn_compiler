# Research: sources/linux/drivers/gpio/gpio-raspberrypi-exp.c

## Purpose
This driver exposes the Raspberry Pi firmware-managed VPU GPIO expander as an 8-line gpiochip. All hardware operations are mailbox firmware property calls.

## Important APIs/Data Structures
`struct rpi_exp_gpio` stores the gpiochip and `struct rpi_firmware` handle. Mailbox payload structs represent firmware get/set config and get/set state requests. Logical GPIO offsets are translated to firmware GPIO numbers by adding `RPI_EXP_GPIO_BASE` (128).

## Control Flow
Probe gets the parent firmware node, obtains a firmware handle, allocates state, fills gpiochip callbacks, and registers the chip. Direction input/output first read current polarity, then send `RPI_FIRMWARE_SET_GPIO_CONFIG` preserving polarity and disabling terminations. Get/set state use `RPI_FIRMWARE_GET_GPIO_STATE` and `RPI_FIRMWARE_SET_GPIO_STATE`.

## Dependencies
The driver depends on device-tree firmware hierarchy, Raspberry Pi firmware mailbox support, platform device binding, and GPIO core.

## Integration Points
It matches `raspberrypi,firmware-gpio` and is named `raspberrypi-exp-gpio`. Firmware responses are considered successful only when the call returns zero and the returned `gpio` field is zero.

## Risks
Every GPIO operation sleeps and depends on firmware availability, so `can_sleep` is true. Direction changes require a preliminary polarity read; failures there block configuration. No IRQ support is provided. Firmware ABI response conventions are critical because nonzero returned GPIO is treated as an I/O error.

## Test/Build Signals
Build requires Raspberry Pi firmware support and GPIO. Runtime validation should cover firmware probe deferral, direction get/set, value get/set, polarity preservation, and error logs from mailbox failures.
