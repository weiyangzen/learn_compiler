# Research: sources/linux/drivers/media/usb/dvb-usb/technisat-usb2.c

## Purpose
`technisat-usb2.c` implements the TechniSat SkyStar USB HD DVB-S/S2 driver with bulk-command I2C access, STV090x/STV6110x frontend stack, LED control, raw IR support, firmware-state detection, EEPROM MAC reading, and isochronous streaming.

## Important APIs/Data Structures
`struct technisat_usb2_state` stores the device pointer, green LED delayed work, power state, last scan code, and a 64-byte buffer. Important routines include `technisat_usb2_i2c_access()`, `technisat_usb2_i2c_xfer()`, LED setters, `technisat_usb2_identify_state()`, `technisat_usb2_power_ctrl()`, `technisat_usb2_eeprom_lrc_read()`, `technisat_usb2_frontend_attach()`, and `technisat_usb2_rc_query()`.

## Control Flow
Probe calls `dvb_usb_device_init()` and starts delayed LED work when enabled. Identify-state selects interface alternate setting 1 and reads firmware version; failed version read marks the device cold. Frontend attach creates STV090x, attaches STV6110x, copies tuner callbacks into the demod config, initializes clocking, sets IF clock to external TS clock, installs voltage control, and starts LED timer configuration. Remote polling fetches raw IR timing data and feeds `ir_raw_event_store()`.

## Dependencies
The file depends on `dvb-usb.h`, `stv090x`, `stv6110x`, rc raw decoder infrastructure, Linux delayed work, USB bulk/control messaging, and firmware `dvb-usb-SkyStar_USB_HD_FW_v17_63.HEX.fw`.

## Integration Points
It integrates with DVB USB I2C and streaming properties, rc-core raw IR mode, frontend GPIO voltage control, EEPROM over I2C, and delayed work for lock-status LED updates.

## Risks
The source contains a duplicated local `udev` declaration in the frontend attach routine in this snapshot. LED work calls frontend status repeatedly and must be cancelled on disconnect. I2C transfer lengths are capped to 62 payload bytes.

## Test/Build Signals
Build requires STV090x/STV6110x and raw IR support. Runtime signals include firmware version logs, MAC LRC validation, frontend attach, LED behavior, raw IR decode, and isochronous endpoint `0x02` streaming.
