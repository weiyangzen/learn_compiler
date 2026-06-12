# Research: sources/linux/drivers/media/common/siano/sms-cards.c

## Purpose
`sms-cards.c` provides board-specific metadata and helper operations for Siano SMS1xxx/SMSxx digital TV devices, including firmware names, default modes, GPIO assignments, LED handling, LNA control, and module autoloading.

## Important APIs/Data Structures
- `sms_boards[]` maps board IDs to `struct sms_board` metadata.
- `sms_get_board()` returns a board descriptor by ID.
- `sms_board_event()` receives board event notifications.
- `sms_board_setup()` applies board-specific initial GPIO states.
- `sms_board_power()` handles power-state GPIO effects.
- `sms_board_led_feedback()` updates signal-strength LEDs.
- `sms_board_lna_control()` controls LNA and RF switch GPIOs for supported boards.
- `sms_board_load_modules()` requests the `smsdvb` module.

## Control Flow
Board lookup validates the ID with `BUG_ON()` and returns the static descriptor. Setup and power paths switch on `smscore_get_board_id(coredev)`, then set GPIOs for supported Hauppauge boards. LED feedback first checks cached LED state with `smscore_led_state()` and avoids redundant GPIO writes; Windham boards drive low/high LED GPIOs based on bit flags. LNA control supports Tiger MiniCard variants by setting RF switch and LNA GPIOs.

Board events are currently mostly placeholders: all known events fall through to `break`, while unknown events log an error.

## Dependencies
- Includes `sms-cards.h`, `smsir.h`, and Linux module support.
- Depends on core APIs declared elsewhere in the Siano subsystem: `smscore_get_board_id()`, `smscore_configure_gpio()`, `smscore_set_gpio()`, and `smscore_led_state()`.
- Uses firmware/mode constants and device types from Siano core headers.
- Uses RC map names when remote support metadata is present.

## Integration Points
- USB/SDIO/core Siano code calls board lookup and setup/power/LED/LNA helpers during probe, mode changes, frontend activity, and power transitions.
- Firmware selection uses `sms_board.fw[mode]` and `default_mode`.
- GPIO configuration bridges board metadata to core GPIO command APIs.
- `sms_board_load_modules()` triggers DVB layer loading.

## Risks
- `sms_get_board()` calls `BUG_ON()` for out-of-range IDs, making invalid IDs fatal.
- Many board event cases are placeholders, so hardware-specific LED/power reactions are limited.
- `sms_set_gpio()` treats negative pins as inverted GPIOs and zero as invalid; board metadata must follow that convention.
- Some board fields are duplicated between short GPIO members and `board_cfg`.

## Test/Build Signals
- Exports all board helper functions with GPL symbols.
- Runtime checks include board-specific GPIO writes during setup, power, LED feedback, and LNA toggling.
- Tests should cover every board ID in `sms_boards[]`, invalid ID handling at caller level, Windham LED state caching, Tiger LNA/RF switch control, and firmware/default-mode metadata.
