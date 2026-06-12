# Research: sources/linux/include/linux/usb/renesas_usbhs.h

## Purpose
Declares platform data and callbacks for the Renesas USBHS controller driver.

## Important APIs/Data Structures
The header defines platform-info structures for driver parameters, pipe configuration, D0/D1 FIFO or DMA capabilities, hardware callbacks, and SoC-specific flags. It also describes ID/VBUS or role-related callbacks used by Renesas USBHS glue.

## Control Flow
Platform code supplies USBHS info to the controller driver. Probe uses the pipe and hardware configuration to initialize resources, then runtime paths use callbacks for power, role, and bus state handling.

## Dependencies
Depends on Renesas USBHS platform driver code, platform-device infrastructure, and USB host/gadget integration.

## Integration Points
Integrates Renesas USBHS SoC hardware with Linux gadget/host roles, pipe allocation, DMA/FIFO setup, and board-specific power/ID/VBUS handling.

## Risks
Pipe and DMA configuration must match the SoC instance. Incorrect platform callbacks can break role detection or power sequencing. Static platform data makes board-variant mistakes hard to detect at compile time.

## Test/Build Signals
Signals include USBHS driver build, probe with platform data, pipe allocation, DMA/FIFO transfers, host/gadget enumeration, and suspend/resume or role-switch events.
