# Research: sources/linux/include/linux/usb/ohci_pdriver.h

## Purpose
Defines platform data for the generic OHCI platform driver.

## Important APIs/Data Structures
`struct usb_ohci_pdata` describes endian quirks (`big_endian_desc`, `big_endian_mmio`, `no_big_frame_no`), port count, and platform power callbacks: `power_on`, `power_off`, and `power_suspend`.

## Control Flow
Platform glue supplies this structure to the OHCI platform driver. Probe and PM paths call the power hooks and configure endian/port behavior before registering the OHCI HCD.

## Dependencies
Depends on platform-device based OHCI glue and the USB HCD framework.

## Integration Points
Integrates non-PCI OHCI controllers with board-specific clocks, regulators, power, and endian quirks.

## Risks
Wrong endian flags can make descriptor or MMIO access invalid. Power hooks must be safe in probe, remove, and suspend contexts. Incorrect port counts can misrepresent root-hub capabilities.

## Test/Build Signals
Signals include OHCI platform probe, root-hub descriptor correctness, register access on endian-sensitive SoCs, and suspend/resume power sequencing.
