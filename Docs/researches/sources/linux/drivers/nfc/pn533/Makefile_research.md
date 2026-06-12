# Research: sources/linux/drivers/nfc/pn533/Makefile

## Purpose
Builds the PN533 common driver and transport modules according to Kconfig selections.

## Important APIs/data structures
Object definitions are `pn533_usb-objs = usb.o`, `pn533_i2c-objs = i2c.o`, and `pn532_uart-objs = uart.o`. Conditional object lines build `pn533.o` for the core and transport objects for selected bus support.

## Control flow
No runtime flow exists. Kbuild links each transport as its own module and the common core as `pn533.o`.

## Dependencies
Depends on `CONFIG_NFC_PN533`, `CONFIG_NFC_PN533_USB`, `CONFIG_NFC_PN533_I2C`, and `CONFIG_NFC_PN532_UART`.

## Integration points
Transport modules depend on exported symbols from the core: common initialization/cleanup, setup, NFC registration, and receive frame handling.

## Risks
Because transports are separate modules, exported symbol availability and module load ordering matter. A mismatch between Kconfig selection and object naming would break module generation.

## Test/build signals
Build should produce `pn533.o` when the core is selected and optional `pn533_usb.o`, `pn533_i2c.o`, and `pn532_uart.o` transport modules.
