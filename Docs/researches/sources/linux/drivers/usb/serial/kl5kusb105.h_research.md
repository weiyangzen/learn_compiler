# Research: sources/linux/drivers/usb/serial/kl5kusb105.h

## Purpose
This header provides protocol constants for the KLSI KL5KUSB105 USB serial adapter driver. It defines the supported PalmConnect VID/PID, vendor request numbers, encoded baud rates, supported data-bit values, read enable/disable command values, and reverse-engineered modem-status masks.

## Important APIs/Data Structures
- `PALMCONNECT_VID` and `PALMCONNECT_PID` identify the known device.
- The anonymous baud enum maps tty speeds such as 115200, 57600, 38400, 9600, 2400, and 1200 to device-specific codes.
- `kl5kusb105a_dtb_7` and `kl5kusb105a_dtb_8` encode supported data sizes.
- `KL5KUSB105A_SIO_SET_DATA`, `KL5KUSB105A_SIO_POLL`, and `KL5KUSB105A_SIO_CONFIGURE` are vendor request ids.
- `KL5KUSB105A_SIO_CONFIGURE_READ_ON` and `_READ_OFF` are request values for enabling/disabling reads.
- `KL5KUSB105A_DSR`, `KL5KUSB105A_CTS`, and `KL5KUSB105A_WANTS_TO_SEND` define interpreted status bits.

## Control Flow
`kl5kusb105.c` includes this header and uses the request constants in open, close, settings changes, and line-state polling. Termios baud mapping selects enum values for `struct klsi_105_port_settings`. Open/close send configure values to toggle device reading, and `tiocmget` maps the status masks to tty modem-line bits.

## Dependencies
The header has no includes and relies on the C driver for context. It is coupled to the reverse-engineered KL5KUSB105 vendor protocol and the usb-serial driver's control-message implementation.

## Integration Points
Its only integration point in this subset is `kl5kusb105.c`. The constants connect Linux tty settings to the device firmware's compact command values.

## Risks
- The comments state modem line interpretation needs sorting out; `KL5KUSB105A_DSR` and `KL5KUSB105A_CTS` currently use the same mask.
- Several baud enum values are marked unchecked, so supported-speed behavior may differ by device/firmware.
- Disabled `#if 0` modem constants document unknown signals and should not be treated as implemented.
- Changes here directly affect wire protocol values and can break device initialization or line-state reporting.

## Test/Build Signals
Build validation is that `kl5kusb105.c` compiles and all referenced constants are defined. Runtime signals include correct binding to PalmConnect ids, successful SET_DATA/POLL/CONFIGURE requests, expected read enable/disable behavior, correct baud-code selection, and observed CTS/DSR reporting against physical signal changes.
