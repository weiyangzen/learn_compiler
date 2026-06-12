# Research: sources/linux/include/linux/soc/ti/omap1-usb.h

## Purpose
Defines OMAP1 USB OTG/UDC base addresses, register offsets, and control/interrupt bit masks for legacy USB support.

## Important APIs/Data Structures
Macros define OMAP1/OMAP2 base addresses, selected OTG/UDC bases, and registers such as `OTG_REV`, `OTG_SYSCON_1`, `OTG_SYSCON_2`, `OTG_CTRL`, `OTG_IRQ_EN`, `OTG_IRQ_SRC`, `OTG_OUTCTRL`, `OTG_TEST`, and `OTG_VENDOR_CODE`, with bit fields for transceiver, pullup/pulldown, role, and interrupt state.

## Control Flow
USB platform code writes control registers to configure OTG/device behavior, enables interrupts, reads sources, and toggles transceiver/output/test bits during setup and state changes.

## Dependencies
Depends on OMAP1 USB register layout and legacy direct register access helpers.

## Integration Points
OMAP1 USB gadget, OTG, host, and board code use this register map for low-level controller setup.

## Risks
USB control bits affect electrical behavior and role switching. Wrong values can prevent enumeration or violate board wiring. Base-address assumptions must match the SoC.

## Test/Build Signals
Build signals are OMAP1 USB users compiling. Runtime signals include USB enumeration, correct IRQ handling, and stable OTG role/control transitions.
