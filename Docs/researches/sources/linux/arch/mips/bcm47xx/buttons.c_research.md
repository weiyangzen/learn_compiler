# Research: sources/linux/arch/mips/bcm47xx/buttons.c

## Purpose
This file maps BCM47xx board identities to GPIO-backed button layouts and registers a `gpio-keys` platform device with the correct key definitions for each supported router model.

## Important APIs/Data Structures
- Dozens of `static const struct gpio_keys_button ...[]` tables define per-board GPIO numbers, key codes, and polarity.
- `bcm47xx_button_pdata` and `bcm47xx_buttons_gpio_keys` hold the shared platform-data/device instance.
- `bcm47xx_buttons_copy()` duplicates `__initconst` button tables into heap memory.
- Public init hook: `bcm47xx_buttons_register()`.

## Control Flow
At registration time, the code queries `bcm47xx_board_get()` to determine the detected board enum. A large `switch` picks the matching button table and calls `bcm47xx_buttons_copy()` to duplicate it into writable memory, because many source tables live in `__initconst`. If no mapping is known, the function returns `-ENOTSUPP` after logging a debug message. Otherwise it registers a single `gpio-keys` platform device that generic input drivers will bind to.

## Dependencies
- Board detection from `board.c`.
- Linux input, GPIO keys, interrupt, and platform-device infrastructure.
- Board enums from `<bcm47xx_board.h>`.

## Integration Points
This file is a consumer of BCM47xx board detection and a producer of generic `gpio-keys` devices. It translates board identity into user-visible reset/WPS/RFKILL/mode-switch buttons.

## Risks
- GPIO polarity varies across boards; the file handles this with separate macros but mistakes would invert button behavior.
- Unsupported boards quietly skip registration rather than failing boot.
- The database must stay in sync with `board.c`; a detectable board with no button mapping receives no input device.

## Test/Build Signals
- Runtime checks include presence of a `gpio-keys` input device and correct event reporting for reset, WPS, RFKILL, and model-specific buttons.
- Board-specific validation is required because GPIO numbers and active levels are entirely table-driven.
