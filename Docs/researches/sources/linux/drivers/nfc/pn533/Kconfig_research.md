# Research: sources/linux/drivers/nfc/pn533/Kconfig

## Purpose
Defines configuration symbols for the PN533/PN532 NFC driver family. It separates the common core from USB, I2C, and UART transport modules.

## Important APIs/data structures
`CONFIG_NFC_PN533` is a hidden tristate core option. `CONFIG_NFC_PN533_USB`, `CONFIG_NFC_PN533_I2C`, and `CONFIG_NFC_PN532_UART` are user-visible transport options that select the core and depend on USB, I2C, or `SERIAL_DEV_BUS` respectively.

## Control flow
No runtime flow exists. Selecting a transport automatically selects the shared core driver.

## Dependencies
The USB option depends on USB, I2C depends on I2C, and UART depends on the serial device bus. The common NFC dependencies are inherited from the broader NFC driver menu.

## Integration points
Consumed by `pn533/Makefile`, which builds `pn533.o`, `pn533_usb.o`, `pn533_i2c.o`, and `pn532_uart.o` based on these symbols.

## Risks
The core option is not directly user-visible, so adding a new transport must remember to `select NFC_PN533`. UART is named PN532 rather than PN533 because that transport targets PN532-style UART devices.

## Test/build signals
Expected module names are `pn533_usb`, `pn533_i2c`, and `pn532_uart` when built as modules, with shared core object `pn533.o` included by selected transports.
