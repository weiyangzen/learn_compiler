# Research: sources/linux/include/uapi/linux/usb/g_printer.h

## Purpose
This header exports status bits and ioctls for the USB printer gadget function.

## Important APIs/Data Structures
Printer status bits include `PRINTER_NOT_ERROR`, `PRINTER_SELECTED`, and `PRINTER_PAPER_EMPTY`. `GADGET_GET_PRINTER_STATUS` reads the current status byte, and `GADGET_SET_PRINTER_STATUS` updates it.

## Control Flow
Userspace serving a printer gadget reads or changes the status exposed to the USB host while data transfer occurs through the gadget's data endpoint interface.

## Dependencies
It relies on ioctl macro definitions from the UAPI environment.

## Integration Points
It integrates userspace printer emulation with the USB gadget printer function and host-side USB printer class drivers.

## Risks
Status bits are host-visible and should reflect the actual emulated device state. Incorrect status can stall print workflows or mislead host drivers.

## Test/Build Signals
Build signals include ioctl constant visibility. Runtime signals include host-visible printer status changes and successful get/set ioctl calls.
