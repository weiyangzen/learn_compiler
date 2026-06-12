# Research: sources/linux/include/linux/usb/ehci_pdriver.h

## Purpose
This header defines platform data for the generic EHCI platform driver.

## Important APIs/Data Structures
`struct usb_ehci_pdata` carries capability-register offset, hardware quirk bits, endian flags, DMA mask support, overcurrent behavior, reset-on-resume behavior, and callbacks for power on/off, suspend power, and pre-setup.

## Control Flow
Platform glue fills this structure before probe. The EHCI platform driver calls power hooks around controller setup and suspend/resume, then applies quirk flags while initializing the HCD.

## Dependencies
It forward declares `struct platform_device` and `struct usb_hcd`.

## Integration Points
SoC and board glue drivers provide this data to reuse the generic EHCI platform HCD implementation.

## Risks
Wrong endian, DMA, or quirk flags can cause register misreads or transfer failures. Power hooks must be ordered with clocks, resets, and VBUS.

## Test/Build Signals
Signals include EHCI platform builds, probe/remove, suspend/resume, and hardware tests on platforms using nondefault quirk flags.
