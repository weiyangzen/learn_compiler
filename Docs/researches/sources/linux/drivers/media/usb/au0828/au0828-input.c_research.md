# Research: sources/linux/drivers/media/usb/au0828/au0828-input.c

## Purpose
This file implements AU0828 remote-control support through the Linux rc-core subsystem, polling an AU8522 IR receiver over I2C and submitting raw IR events.

## Important APIs/data structures
`struct au0828_rc` stores device, `rc_dev`, names, polling work, I2C address, and key-read callback. Key functions include `au0828_rc_register()`, `au0828_rc_unregister()`, `au0828_rc_suspend()`, `au0828_rc_resume()`, `au0828_rc_start()`, `au0828_rc_stop()`, and `au0828_get_key_au8522()`. The `disable_ir` module parameter suppresses registration.

## Control flow
Registration probes I2C address `0x47`, allocates an rc-core raw device, selects a keymap and read callback for supported boards, and registers the device. Opening the rc device enables IR and schedules delayed polling. The polling worker reads AU8522 IR data, reconstructs pulse/space events, fakes the missing first pulse for NEC or RC5, stores events, and reschedules itself.

## Dependencies
The file depends on AU0828 board state/I2C adapter, Linux delayed work, USB input IDs, and rc-core raw IR decoding.

## Integration points
`au0828-core.c` calls RC register/unregister/suspend/resume. Supported board IDs come from `au0828-cards.h`, and RC input identity is derived from USB descriptors.

## Risks
Only boards with known AU8522 IR wiring are supported. The decoder workaround is protocol-specific and only allows NEC/NECX/NEC32/RC5. Disconnect handling must prevent I2C polling after the USB device is gone.

## Test/build signals
Runtime signals include `Remote controller ... initialized`, rc-core device creation, decoded key events for Hauppauge remotes, and no polling errors after suspend, resume, or disconnect.
