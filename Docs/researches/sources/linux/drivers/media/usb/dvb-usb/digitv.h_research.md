# Research: sources/linux/drivers/media/usb/dvb-usb/digitv.h

## Purpose
This header defines the private state and USB command constants for the Nebula uDigiTV driver. It documents the fixed 7-byte control-message protocol used by `digitv.c`.

## Important APIs/Data Structures
- `struct digitv_state` stores whether the attached frontend is NXT6000 and provides 7-byte send/receive buffers used by `digitv_ctrl_msg`.
- Protocol macros include `USB_READ_EEPROM`, `USB_READ_COFDM`, `USB_WRITE_COFDM`, `USB_WRITE_TUNER`, `USB_READ_REMOTE`, `USB_WRITE_REMOTE`, `USB_WRITE_REMOTE_TYPE`, and `USB_DEV_INIT`.
- `DVB_USB_LOG_PREFIX` is set to `digitv` before including `dvb-usb.h`.

## Control Flow
There is no direct control flow. The command definitions are consumed by `digitv_ctrl_msg`, I2C transfer handlers, tuner setup, and remote polling in `digitv.c`.

## Dependencies
The header includes `dvb-usb.h`. The protocol described here depends on the uDigiTV firmware behavior: command byte, `VV` register/selector byte, length byte, and up to four data bytes.

## Integration Points
`digitv.c` allocates `struct digitv_state` via `digitv_properties.size_of_priv` and uses its buffers for all control transfers. The command constants are the ABI between the Linux driver and the USB device firmware.

## Risks
The control protocol has a hard payload limit of four bytes. Any extension must update both the header contract and the implementation bounds in `digitv_ctrl_msg`. The comments note incomplete knowledge for `USB_DEV_INIT`, so using that command without hardware traces is risky.

## Test/Build Signals
Build signal is successful inclusion by `digitv.c`. Runtime validation should confirm every command used by the driver still matches firmware expectations: COFDM register read/write, tuner writes on NXT6000 hardware, remote reads/clears, and remote type selection.
