# Research: sources/linux/arch/arm/mach-s3c/gpio-samsung-s3c64xx.h

## Purpose
Declares the S3C64XX GPIO bank sizes, bank start indices, and global pin-numbering macros.

## Important APIs/Data Structures
- `S3C64XX_GPIO_*_NR` constants define each bank’s pin count.
- `S3C64XX_GPIO_NEXT()` and `enum s3c_gpio_number` build the global bank start indices, optionally leaving debug spacing through `CONFIG_S3C_GPIO_SPACE`.
- `S3C64XX_GPA(n)` through `S3C64XX_GPQ(n)` convert bank-local offsets to global GPIO numbers.
- `S3C64XX_GPIO_END`, `S3C_GPIO_END`, and `GPIO_BOARD_START` define the end of SoC-native pins and the start of board-specific virtual numbering.

## Control Flow
No executable flow is present. The numbering scheme is consumed by the GPIO core, board files, and peripheral setup code.

## Dependencies
Active only under `CONFIG_GPIO_SAMSUNG`.

## Integration Points
Included through `gpio-samsung.h` and used by the Samsung GPIO layer plus any S3C64XX board/peripheral code that references pin numbers directly.

## Risks
The numbering macros are pervasive. An off-by-one or wrong bank size would corrupt pin lookups, IRQ mapping, and board-level GPIO assignments.

## Test/Build Signals
Indirect validation comes from consistent GPIO numbering across the Samsung machine files and correct device behavior on hardware.
