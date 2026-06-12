# Research: sources/linux/drivers/media/common/siano/sms-cards.h

## Purpose
`sms-cards.h` declares board IDs, board metadata structures, board event enums, LED constants, and board helper prototypes for Siano SMS1xxx/SMSxx devices.

## Important APIs/Data Structures
- Board ID macros define IDs from `SMS_BOARD_UNKNOWN` through `SMS1XXX_BOARD_PCTV_77E`.
- `struct sms_board_gpio_cfg` contains detailed GPIO assignment fields for LNAs, RF switches, LEDs, IR, EEPROM write-protect, MRC, and host SPI signaling.
- `struct sms_board` stores device type, name, firmware names by mode, GPIO config, RC map, selected GPIO shortcuts, interface number, default mode, MTU, crystal, and antenna config.
- `enum SMS_BOARD_EVENTS` lists power, bind, scan, emergency-warning, lock/unlock, reception, and multiplex events.
- Public prototypes cover board lookup, event handling, setup, LED feedback, power, LNA control, and module loading.

## Control Flow
The header has no executable flow. It defines the contract consumed by Siano card, core, USB/SDIO, IR, and DVB code.

## Dependencies
- Includes `smscoreapi.h`, Linux USB declarations, and `smsir.h`.
- Uses Siano core types such as `enum sms_device_type_st`, `struct smscore_device_t`, `DEVICE_MODE_MAX`, and antenna configuration types.
- Uses RC map strings when remote-control support is integrated.

## Integration Points
- `sms-cards.c` implements the declared helpers and fills `struct sms_board` descriptors.
- Siano transport/core code uses board IDs and metadata during probe and configuration.
- DVB and IR layers rely on board metadata for module loading and RC map selection.

## Risks
- Board IDs are macros rather than an enum, so type checking is limited.
- `struct sms_board` exposes mutable pointers and GPIO fields directly to subsystem code.
- The global `extern struct smscore_device_t *coredev` declaration suggests shared global state outside this file set.
- Callers must ensure board IDs are valid before passing them to `sms_get_board()`.

## Test/Build Signals
- Build failures reveal prototype drift between this header and `sms-cards.c`.
- Runtime validation is indirect through board setup, GPIO control, firmware selection, and module loading.
- Header consumers should be built with RC enabled and disabled to catch dependency issues around `smsir.h`.
