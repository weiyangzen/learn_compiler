# Research: sources/linux/drivers/usb/common/Makefile

## Purpose
This Makefile links the shared USB common module and optional common-side USB support drivers.

## Important APIs and Data Structures
Kbuild variables are the interface here: `obj-$(CONFIG_USB_COMMON) += usb-common.o`, `usb-common-y += common.o`, conditional `usb-common-$(CONFIG_TRACING) += debug.o`, conditional `usb-common-$(CONFIG_USB_LED_TRIG) += led.o`, and separate objects for `usb-conn-gpio.o`, `usb-otg-fsm.o`, and `ulpi.o`.

## Control Flow
Kbuild first decides whether to build `usb-common.o`, then composes it from mandatory common helpers plus tracing and LED-trigger pieces. Independent config symbols build the GPIO connector driver, OTG FSM implementation, and ULPI bus as built-in or modules according to their Kconfig value.

## Dependencies
The rules depend on `CONFIG_USB_COMMON`, `CONFIG_TRACING`, `CONFIG_USB_LED_TRIG`, `CONFIG_USB_CONN_GPIO`, `CONFIG_USB_OTG_FSM`, and `CONFIG_USB_ULPI_BUS`. Source-level dependencies are declared in the corresponding C files.

## Integration Points
This file connects common helper exports in `common.c`, trace decoding in `debug.c`, LED trigger registration in `led.c`, the OTG state machine, the ULPI bus, and the GPIO connector platform driver to the USB build.

## Risks
`debug.o` is only linked into `usb-common` when tracing is enabled, so callers of `usb_decode_ctrl()` must match that configuration. `led.o` is folded into `usb-common`, while `ulpi`, `usb-otg-fsm`, and `usb-conn-gpio` are separate link units; symbol ownership and module unload paths differ accordingly.

## Test and Build Signals
Expected build outputs are `usb-common`, optional `usb-conn-gpio`, optional `usb-otg-fsm`, and optional `ulpi`. Link errors around `usb_decode_ctrl`, `usb_led_activity`, `otg_statemachine`, or ULPI registration helpers point to Makefile/Kconfig mismatches.
