# Research: sources/linux/drivers/usb/renesas_usbhs/rza.c

## Purpose

This file provides RZ/A1 platform initialization and platform-info for the Renesas USBHS common driver. It configures USB clock selection, enables the USB PLL, and sets suspend mode before common USBHS operation begins.

## Important APIs/Data Structures

The exported object is `usbhs_rza1_plat_info`. Its hardware init callback is `usbhs_rza1_hardware_init()`, and it uses `usbhs_get_id_as_gadget()` for ID selection. Driver parameters set `has_new_pipe_configs = 1`.

## Control Flow

Hardware init locates `usb_x1` and `extal` clock nodes by name, reads their `clock-frequency` values, and selects the 12 MHz external clock through `SYSCFG.UCKSEL` when no 48 MHz USB clock is present and `extal` is 12 MHz. It returns an error if neither acceptable clock source exists. It then enables the USB PLL with `SYSCFG.UPLLE`, waits 1-2 milliseconds, and sets `SUSPMODE.SUSPM`.

## Dependencies

The file depends on OF node lookup, common USBHS register helpers, delay helpers, platform devices, and the RZ/A header declaration.

## Integration Points

`common.c` selects `usbhs_rza1_plat_info` for the `renesas,rza1-usbhs` compatible and invokes the hardware init callback during probe. The resulting clock/PLL state is a prerequisite for later common register access and host/gadget mode operation.

## Risks

The code uses global node-name lookups for `usb_x1` and `extal`, which is fragile if device-tree clock nodes are named differently. Missing clock-frequency properties default to zero and can force an error. Comments note that channel 0 controls both channels, so initializing multiple instances must account for shared clock-selection state.

## Test/Build Signals

Build validation requires OF and common USBHS definitions. Runtime signals include successful clock-frequency discovery, no "48MHz USB clock or 12MHz main clock is required" error, PLL enable delay completion, `SUSPMODE.SUSPM` set, and successful common probe afterward.
