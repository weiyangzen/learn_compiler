# Research: sources/linux/drivers/reset/reset-raspberrypi.c

## Purpose
Implements the Raspberry Pi firmware reset provider, currently focused on resetting the Pi 4 VL805 USB/xHCI device through VideoCore firmware.

## Important APIs/Data Structures
`struct rpi_reset` embeds `reset_controller_dev` and stores an `rpi_firmware` handle. The only reset operation is `.reset`, implemented by `rpi_reset_reset()`.

## Control Flow
Probe gets the parent firmware node, obtains the firmware interface with `devm_rpi_firmware_get()`, allocates private state, and registers a reset controller with `RASPBERRYPI_FIRMWARE_RESET_NUM_IDS` lines. A reset request switches on the ID; the USB reset sends `RPI_FIRMWARE_NOTIFY_XHCI_RESET` with the hardcoded PCI address encoding and then waits briefly for VL805 startup.

## Dependencies
Depends on OF, platform devices, reset-controller core, Raspberry Pi firmware APIs, delay helpers, and `raspberrypi,firmware-reset.h` binding IDs.

## Integration Points
The compatible string is `raspberrypi,firmware-reset`. Consumers use firmware reset IDs, and the driver relies on the parent firmware device node for VideoCore communication.

## Risks
Only the USB ID is implemented; other IDs return `-EINVAL`. Firmware availability can defer probing. The hardcoded PCI address is correct for fixed Pi 4 wiring but would be wrong for a different topology.

## Test/Build Signals
Compile coverage requires the Raspberry Pi firmware interface. Runtime success is a registered reset controller and a firmware property call returning zero during USB reset.
