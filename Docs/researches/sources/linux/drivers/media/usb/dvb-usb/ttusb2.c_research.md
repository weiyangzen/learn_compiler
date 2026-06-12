# Research: sources/linux/drivers/media/usb/dvb-usb/ttusb2.c

## Purpose
`ttusb2.c` supports Technotrend/Pinnacle TTUSB2 protocol devices such as Pinnacle 400e/450e, TT-connect S-2400, and TT-connect CT-3650. It handles the TTUSB command protocol, I2C tunneling, DVB-S and DVB-C/T frontends, CI, RC5 remote control, and isochronous streaming.

## Important APIs/Data Structures
`struct ttusb2_state` stores CA state, CI mutex, transaction ID, and last RC key. Key functions are `ttusb2_msg()`, TT3650 CI accessors, `ttusb2_i2c_xfer()`, `tt3650_rc_query()`, `ttusb2_identify_state()`, `ttusb2_power_ctrl()`, frontend attach callbacks, tuner attach callbacks, and property tables for 400e/S-2400/CT-3650.

## Control Flow
`ttusb2_probe()` tries three property tables. `ttusb2_msg()` wraps every command in `0xaa id cmd len` and validates `0x55 id cmd len` replies. I2C transfer packages write/read lengths into `CMD_I2C_XFER`. DVB-S devices attach TDA10086 plus TDA826x/LNBP21. CT-3650 first attaches TDA10023 and CI, then a second TDA10048 frontend with gate delegation.

## Dependencies
Dependencies include `ttusb2.h`, `tda826x`, `tda10086`, `tda1002x`, `tda10048`, `tda827x`, `lnbp21`, `dvb_ca_en50221`, rc-core, and DVB USB generic control.

## Integration Points
It registers a USB driver named `dvb_usb_ttusb2`, uses Cypress FX2 firmware for some devices, identifies cold state from missing manufacturer/product strings, exposes isochronous endpoint `0x02`, and registers CA support for CT-3650.

## Risks
The snapshot includes duplicated code text around `tt3650_ci_slot_reset()` and `ttusb2_probe()`, which can threaten compilation. The I2C implementation warns that more than two messages are not handled. Static I2C buffers serialize through the adapter mutex.

## Test/Build Signals
Build requires the listed frontend/tuner/CI modules. Runtime signals include valid TTUSB command replies, frontend/tuner attach, CI initialization for CT-3650, RC5 key events, and isochronous TS transfer.
