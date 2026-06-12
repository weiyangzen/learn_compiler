# Research: sources/linux/drivers/media/usb/au0828/au0828-cards.c

## Purpose
This file contains AU0828 board descriptions, USB ID matching, GPIO reset sequencing, tuner callbacks, EEPROM interpretation, and analog frontend setup.

## Important APIs/data structures
`au0828_boards[]` maps board IDs to tuner type/address, I2C speed, IR/analog capability, and input routing. `au0828_usb_id_table[]` maps USB VID/PID pairs to board IDs. Functions include `au0828_gpio_setup()`, `au0828_tuner_callback()`, `au0828_card_setup()`, `hauppauge_eeprom()`, and `au0828_card_analog_fe_setup()`.

## Control flow
Probe copies a board template from `au0828_boards[]`, powers the bridge, calls GPIO setup to reset board components, registers I2C, then calls `au0828_card_setup()`. Card setup reads Hauppauge EEPROM data when available, adjusts tuner type, and registers analog V4L2 subdevices for the decoder and tuner when analog support is enabled.

## Dependencies
The file depends on AU0828 register accessors, AU8522 routing constants, tuner core definitions, V4L2 subdevice registration, and tveeprom parsing.

## Integration points
`au0828-core.c` consumes the USB ID table and board setup functions. `au0828-dvb.c` uses the board ID and tuner type to attach the digital frontend/tuner. `au0828-video.c` uses input routing and audio callbacks.

## Risks
USB ID table entries must use valid `driver_info` indexes into `au0828_boards[]`. GPIO reset values are board-specific and can break tuner/demodulator bring-up. The comment warns that adding V4L2-capable devices here may also require updating USB audio quirks outside this subset.

## Test/build signals
Runtime signals include correct board name in probe logs, successful EEPROM reads on Hauppauge boards, working tuner reset callback, and visible analog inputs matching the board table.
