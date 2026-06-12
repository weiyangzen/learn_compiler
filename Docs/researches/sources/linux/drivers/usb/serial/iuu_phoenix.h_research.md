# Research: sources/linux/drivers/usb/serial/iuu_phoenix.h

## Purpose
This header defines the USB IDs, command opcodes, status codes, UART parameters, card-detect bits, baud constants, clock constants, and voltage encodings used by the Infinity USB Unlimited Phoenix driver. It is the local protocol vocabulary consumed by `iuu_phoenix.c`.

## Important APIs and Data Structures
The header does not define functions or C structures. It defines `IUU_USB_VENDOR_ID`, `IUU_USB_PRODUCT_ID`, and `IUU_USB_OP_TIMEOUT` for device identity and timeout convention. Command constants cover generic programmer operations (`IUU_GET_FIRMWARE_VERSION`, `IUU_GET_PRODUCT_NAME`, `IUU_GET_STATE_REGISTER`, `IUU_SET_LED`), reset and VCC control (`IUU_RST_SET`, `IUU_RST_CLEAR`, `IUU_SET_VCC`), UART control (`IUU_UART_ENABLE`, `IUU_UART_DISABLE`, `IUU_UART_WRITE_I2C`, `IUU_UART_ESC`, `IUU_UART_RX`, `IUU_UART_CHANGE`, `IUU_UART_TX`), AVR/PIC/EEPROM programming commands, and delays.

It also defines operation status codes, parity values, smartcard/SIM insertion flags, stop-bit encodings, precomputed baud constants, supported clock frequencies, card insertion masks, device error bit, and VCC encodings for 5 V and 3 V.

## Control Flow
The header has no executable flow. In `iuu_phoenix.c`, these constants select which byte sequences are sent over bulk endpoints. Open uses UART enable and clock constants; the poll loop repeatedly sends `IUU_UART_RX`; writes use `IUU_UART_ESC` followed by `IUU_UART_TX`; termios changes use `IUU_UART_CHANGE`, parity values, stop-bit values, and baud range logic; reset uses `IUU_RST_SET`, `IUU_DELAY_MS`, and `IUU_RST_CLEAR`; sysfs VCC writes use `IUU_SET_VCC`.

## Dependencies
The header assumes standard integer literal use and is included directly by `iuu_phoenix.c` after Linux USB serial headers. It has no include guard in the shown file, so repeated inclusion would rely on compilation context avoiding duplicates.

## Integration Points
The USB ID constants are used in the driver's `usb_device_id` table. Command constants integrate the Linux USB serial callbacks with the Phoenix device firmware protocol. Baud, parity, stop-bit, clock, and VCC constants connect tty termios and sysfs/module settings to device-specific command bytes.

## Risks
Because this header mirrors device firmware opcodes, incorrect values would cause silent device misconfiguration. Some command groups for AVR, PIC, and EEPROM are defined even though the serial driver uses only a subset, so unused definitions may be stale. The unusual `IUU_INVALID_voidERFACE` spelling appears in a status-code macro and should not be casually renamed if any consumer expects it. Lack of an include guard is a maintainability risk if future code includes it from multiple paths.

## Test and Build Signals
Build signals include successful resolution of all `IUU_*` references in `iuu_phoenix.c`. Runtime signals include matching the Infinity USB Unlimited Phoenix VID/PID, successful UART enable/disable and RX/TX command sequences, correct parity/stop-bit command formation, successful LED/status/reset/VCC commands, and expected behavior for 3.579 MHz, 3.680 MHz, and 6.000 MHz clock modes.
