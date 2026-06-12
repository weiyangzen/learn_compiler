# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_dev_usb_usbd.h

## Purpose
This header defines BCM63xx USB-device platform data and the registration hook for the USB gadget-side controller.

## Important APIs/Data Structures
The key data structure is `struct bcm63xx_usbd_platform_data` with `use_fullspeed` and `port_no`. The main API is `bcm63xx_usbd_register(const struct bcm63xx_usbd_platform_data *pd)`.

## Control Flow
Board code fills the platform data to describe PHY/board limitations and invokes the register function. The USB-device implementation then configures the appropriate port and speed mode during probe.

## Dependencies
The header is self-contained and relies on the BCM63xx USB-device implementation and per-CPU address/IRQ tables elsewhere in the machine support code.

## Integration Points
It integrates board-specific USB PHY capabilities with the BCM63xx gadget controller driver. It likely works together with `bcm63xx_iudma.h` for endpoint DMA descriptor handling.

## Risks
The semantics are compact: `use_fullspeed` encodes a board limitation, not a negotiated result. A wrong `port_no` or speed restriction will cause runtime misbehavior without compile-time feedback.

## Test/Build Signals
Build validation is simple. Runtime signals are correct gadget-controller registration, proper port selection on multi-PHY chips, and expected full-speed vs high-speed behavior.
